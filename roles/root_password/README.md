root_password
=============

Sets a root password for local emergency logins at the console. Only root gets a
password; ssh stays key-only (the `base` role sets `PermitRootLogin without-password`).

On the controller the role generates a password with `root_password_generate_command`
(default `ppgen -q 5`, see [mgit-at/devtools](https://github.com/mgit-at/devtools)) when
`<root_password_secrets_path>/<inventory_hostname>.vault.yml` does not exist yet, hashes
it (sha512-crypt) and stores both with `ansible-vault encrypt`: `vault_root_password`
(plaintext) and `vault_root_password_hash`. Later runs only read the hash (`unvault`
lookup) and set it, so the role is idempotent.

The plaintext never reaches the managed host: generation, hashing and encryption run on
the controller with pipelining (no module files with the plaintext on disk), and only the
hash is sent. Keep `root_password_secrets_path` out of `group_vars`/`host_vars`, so the
inventory never loads the plaintext as a host variable.

Not supported with this role:

- `ANSIBLE_DEBUG`: it ignores `no_log` and would print the password.
- `ANSIBLE_KEEP_REMOTE_FILES=1`: it disables pipelining, so the encryption task's
  module file with the plaintext stays in `~/.ansible/tmp` on the controller.

Read a password:

```sh
ansible-vault view secrets/root_password/<host>.vault.yml
```

Rotate: delete the host's vault file and run the role again.

The role only creates a vault file in an existing `root_password_secrets_path`. If the
directory is missing, it fails instead of generating, because that almost always means
a wrong path and generating would silently rotate the password. Create the directory
once before the first host.

Variables
---------

| Variable | Default | |
|---|---|---|
| `root_password_generate_command` | `ppgen -q 5` | prints a new password on stdout |
| `root_password_secrets_path` | `{{ playbook_dir }}/secrets/root_password` | directory with one `<inventory_hostname>.vault.yml` per host |
| `root_password_hash_rounds` | `656000` | sha512-crypt rounds |
