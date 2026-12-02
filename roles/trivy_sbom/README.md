trivy_sbom
==========

This role makes a daily CycloneDX SBOM of the host with [Trivy](https://trivy.dev) and uploads
it to [Dependency-Track](https://dependencytrack.org). Trivy is installed from its GitHub
release.

- The scan runs as root with no network and a read-only system; the upload runs as a throwaway
  user that gets the upload key from systemd and may reach the network.
- Only the running kernel is in the SBOM, other installed kernels are left out.
- Container images of running Docker containers are listed by digest, for a central scan.
- Apps under `trivy_sbom_app_dirs` (directories with a `current` link, e.g. from Deployer) and
  `trivy_sbom_plain_apps` get projects of their own, scanned from their live release only.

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
