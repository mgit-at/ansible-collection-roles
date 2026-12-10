# mgIT roles Collection for Ansible
[![CI](https://github.com/mgit-at/ansible-collection-roles/workflows/CI/badge.svg?event=push)](https://github.com/mgit-at/ansible-collection-roles/actions)

[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/mgit-at/ansible-collection-roles/main.svg)](https://results.pre-commit.ci/latest/github/mgit-at/ansible-collection-roles/main)

<!-- no Codecov (yet?) [![Codecov](https://img.shields.io/codecov/c/github/ansible-collections/REPONAMEHERE)](https://codecov.io/gh/ansible-collections/REPONAMEHERE) -->

This collection contains common roles in active use by mgIT GmbH.

## Code of Conduct

We follow the [Ansible Code of Conduct](https://docs.ansible.com/ansible/devel/community/code_of_conduct.html) in all our interactions within this project.

If you encounter abusive behavior, please refer to the [policy violations](https://docs.ansible.com/ansible/devel/community/code_of_conduct.html#policy-violations) section of the Code for information on how to raise a complaint.
This is obvioulsy NOT a repository under the `ansible_community` GitHub organization, so please get in touch with mgIT GmbH instead of raising a complaint with the Ansible Community team.
Still you can expect your complaint to be treated very similarly.

## Communication

Releases etc. are announced on GitHub in this repository (https://github.com/mgit-at/ansible-collection-roles) and Issues, PRs etc. are the intended main communication channel.

If you need to communicate in private, you can contact us via the "Contact" section on [our homepage](https://mgit.at/).

## Contributing to this collection

Any kind of contribution is very welcome.

You don't know how to start? Refer to our [contribution guide](CONTRIBUTING.md)!

We use the following guidelines:

* [CONTRIBUTING.md](CONTRIBUTING.md)
* [Ansible Community Guide](https://docs.ansible.com/ansible/latest/community/index.html)
* [Ansible Development Guide](https://docs.ansible.com/ansible/devel/dev_guide/index.html)
* [Ansible Collection Development Guide](https://docs.ansible.com/ansible/devel/dev_guide/developing_collections.html#contributing-to-collections)

## Governance

This collection is maintained and provided by mgIT GmbH.
It is in active daily use, so in the end the deciding factor will be if a proposed change helps in our daily work.
External views and contributions are of course very valuable to have and we appreciate feedback, BUT this is not a community project or a democracy (just to set no wrong expectations).

## Tested with Ansible

Sanity tests run against the supported `ansible-core` releases (currently 2.19 to 2.22, plus `devel`), the roles are tested with molecule on `ansible-core` 2.21.
It only contains roles (which are a bit harder to test than plugins/modules).

## External requirements

Any external requirements are documented in the roles themselves.

## Included content

### roles/base

Role to set up the base configuration of an Ubuntu/Debian server.
Intended to be run against a clean installation with only a default `sshd` running and access to an up-to-date mirror.

### roles/root_password

Role that sets a vault-stored root password for local emergency logins at the console; ssh stays key-only.

### roles/trivy_sbom

Role that makes a daily SBOM of the host with Trivy and uploads it to Dependency-Track.

## Using this collection

TODO: Create tests and refer as usage example (likely requires actual VMs, not containers...).

### Installing the Collection from Ansible Galaxy

Before using this collection, you need to install it with the Ansible Galaxy command-line tool:
```bash
ansible-galaxy collection install mgit_at.roles
```

You can also include it in a `requirements.yml` file and install it with `ansible-galaxy collection install -r requirements.yml`, using the format:
```yaml
---
collections:
  - name: mgit_at.roles
```

Note that if you install the collection from Ansible Galaxy, it will not be upgraded automatically when you upgrade the `ansible` package. To upgrade the collection to the latest available version, run the following command:
```bash
ansible-galaxy collection install mgit_at.roles --upgrade
```

You can also install a specific version of the collection, for example, if you need to downgrade when something is broken in the latest version (please report an issue in this repository). Use the following syntax to install version `0.1.0`:

```bash
ansible-galaxy collection install mgit_at.roles:==0.1.0
```

See [Ansible Using collections](https://docs.ansible.com/ansible/devel/user_guide/collections_using.html) for more details.

## Testing this collection

### Molecule

Every role with a `molecule/` directory is tested with molecule on pull requests, on pushes to `main` and weekly, on small throwaway VMs. Each scenario runs the role twice (the second run must change nothing), checks the result, reboots and checks again.

Two backends create the VMs, chosen with `MOLECULE_BACKEND`:

- `hcloud` (default): servers on Hetzner Cloud, needs `HCLOUD_TOKEN` (a read-write token for a project that holds nothing else).
- `incus`: VMs on an Incus host, typically your own machine. Much faster for repeated runs (no queue, cached images, VMs start in seconds).

#### Run it locally

Install the versions CI uses, in a venv or with `uv tool install`:

```sh
pip install 'molecule==26.10.0' 'ansible-core~=2.21.0' hcloud
```

Or let pre-commit do it: `pre-commit run --hook-stage manual molecule-base` runs the base role's job exactly like CI (the hooks are listed in `.pre-commit-config.yaml`; `MOLECULE_BACKEND` and the variables below are passed through).

With Incus (needs KVM; `incus launch images:debian/13/cloud t --vm` must work for your user):

```sh
cd roles/base
MOLECULE_BACKEND=incus molecule test              # whole sequence, VMs are deleted at the end
MOLECULE_BACKEND=incus molecule converge          # keep the VMs and iterate on the role
MOLECULE_BACKEND=incus molecule verify
MOLECULE_BACKEND=incus molecule destroy
```

`MOLECULE_INCUS_REMOTE` and `MOLECULE_INCUS_PROJECT` select another remote or project. Molecule logs in with ssh (the roles configure sshd, and some tests check ssh logins), so the machine running molecule must reach the VMs' network: true for your own Incus host, not for a remote one whose bridge isn't routed to you. The VMs get 2 CPUs and 4 GiB like the Hetzner `cx23`; a platform can set `incus_image`, `incus_cpu` and `incus_memory`.

With Hetzner:

```sh
export HCLOUD_TOKEN=...
cd roles/base
molecule test
```

To log in to a running VM, the address and key are in `~/.cache/molecule/<role>/<scenario>/inventory/ansible_inventory.yml`, for example: `ssh -o IdentitiesOnly=yes -i ~/.cache/molecule/base/default/ssh_key root@<address>`.

## Release notes

See the [changelog](https://github.com/ansible-collections/REPONAMEHERE/tree/main/CHANGELOG.rst).

## Roadmap

Start publishing roles that are in common use internally.

## More information

<!-- List out where the user can find additional information, such as working group meeting times, slack/IRC channels, or documentation for the product this collection automates. At a minimum, link to: -->

- [mgIT Website](https://mgit.at/)
## Licensing

Apache-2.0 License

See [LICENSE](LICENSE) to see the full text.

Copyright 2021 mgIT GmbH.
