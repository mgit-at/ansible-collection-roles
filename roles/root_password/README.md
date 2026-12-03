root_password
=============

Sets a root password for local emergency logins at the console. Only root gets a
password; ssh stays key-only (the `base` role sets `PermitRootLogin without-password`).

On the controller the role generates a password with `root_password_generate_command`
(default `ppgen -q 5`, see [mgit-at/devtools](https://github.com/mgit-at/devtools)) when
`<root_password_secrets_path>/root_password.vault.yml` does not exist yet, and stores it
there with `ansible-vault encrypt`: `vault_root_password` (plaintext) and
`vault_root_password_hash` (sha512-crypt). `root_password.ref.yml` next to it maps them
to `root_password` and `root_password_hash`. The default path is the host's `host_vars`
directory in the inventory.

Read a password:

```sh
ansible-vault view inventory/host_vars/<host>/root_password.vault.yml
```

Rotate: delete `root_password.vault.yml` and run the role again.

Variables
---------

| Variable | Default | |
|---|---|---|
| `root_password_generate_command` | `ppgen -q 5` | prints a new password on stdout |
| `root_password_secrets_path` | `{{ inventory_dir }}/host_vars/{{ inventory_hostname }}` | where the vault and ref files go |
| `root_password_hash_rounds` | `656000` | sha512-crypt rounds |
