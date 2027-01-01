trivy_sbom
==========

This role makes a daily CycloneDX SBOM of the host with [Trivy](https://trivy.dev) and uploads
it to [Dependency-Track](https://dependencytrack.org). Trivy is installed from its GitHub
release.

- The scan runs as root with no network and a read-only system; the upload runs as a throwaway
  user that gets the upload key from systemd and may reach the network.
- Only what root alone can write is scanned for the host, see [What is scanned](#what-is-scanned).
- Only the running kernel is in the SBOM, other installed kernels are left out.
- Container images of running Docker containers are listed by digest, for a central scan.
- Apps under `trivy_sbom_app_dirs` (directories with a `current` link, e.g. from Deployer) and
  `trivy_sbom_plain_apps` get projects of their own, scanned from their live release only.

What is scanned
---------------

Trivy believes every package and SBOM file it finds. If it read a file that a visitor of a website
uploaded, that file could add packages to the host's SBOM. So who can write to a path decides:

| Path | Scan |
|---|---|
| only root can write | scanned with the host; SBOM files (`*.cdx.json`, `*.spdx.json`) count only below `/usr` and `/opt` |
| somebody else can write | not scanned |
| `/home`, `/root`, `/tmp`, `/run`, `/var/lib`, `/var/cache` and other runtime data | not scanned, except the package database and Ruby gems |
| an app in `trivy_sbom_app_dirs` or `trivy_sbom_plain_apps` | on its own, as the user its code belongs to, without what others than this user can write |
| an app that can change its own code | on its own and whole; all components in its SBOM have the property `mgit:trivy_sbom:changes_itself`, because whoever takes over the app can change the list |

An app can change its own code if it belongs to one of `trivy_sbom_service_users` (`www-data`), or
if others can write to its directory.

**Software in skipped directories is missing from the SBOM until it is declared as an app.** The scan
reports what looks like a PHP, Node.js, Python or WordPress app there. Single programs, such as a Go
binary in `/home`, are not noticed. To see the reports:

    journalctl -u trivy-sbom-scan.service | grep 'not scanned'

If the scan of an app fails, the host and the other apps are still uploaded, and
`trivy-sbom.service` fails afterwards.

Dependency-Track
----------------

With `trivy_sbom_dt_user` and `trivy_sbom_dt_password` the role manages the host's projects in
Dependency-Track itself: a collection per host below `trivy_sbom_parent_uuid`, a project
`<host>/host` (version `rolling`), and a team and service account that may only upload to the
host's own projects. It creates the upload key and renews it on a playbook run within the last
`trivy_sbom_key_renew_days` of its lifetime.

Where the playbook gets no Dependency-Track login, set `trivy_sbom_upload_key` to a key made
elsewhere for the host's project. The role then only installs the key; apps and local images,
whose projects the role would create, are not possible then. Such a key is not renewed by the
role.

See `defaults/main.yml` for all variables.
