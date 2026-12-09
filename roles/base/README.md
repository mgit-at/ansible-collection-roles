Base Role
=========

This role installs basic packages and does basic system hardening.

To use specific ssh configuration set the flag:
```
base_sshd_extended_conf: true
```

sshd: only key logins by default. For hosts whose users log in with passwords (e.g. sftp):
```
base_ssh_password_authentication: "yes"
```
Keyboard-interactive authentication is left at the distribution default, which is off on all
supported releases (the molecule test checks it).

ssh host certificate (off by default): the host's ed25519 key gets a certificate from an ssh CA,
so clients with an `@cert-authority <hosts> <ca.pub>` line in `known_hosts` trust it without a
first-use prompt. The plain host key and its fingerprint stay the same; clients without the CA
line keep using trust on first use as before (the molecule scenario `ssh-host-ca` checks this).
```
base_ssh_host_ca_enabled: true
base_ssh_host_ca_public_key: "ssh-ed25519 AAAA... my-host-ca"
base_ssh_host_ca_private_key: "{{ vault_ssh_host_ca_private_key }}"  # only needed to (re-)sign
base_ssh_host_ca_extra_principals: [host.example.org, 192.0.2.10]
```
Principals are the inventory name, `ansible_host` and `base_ssh_host_ca_extra_principals`. Signing
happens on the controller in a private ssh-agent that holds the CA key for at most 5 minutes; the
key is passed over stdin and never written to a file (needs `ssh-agent`, `ssh-add` and
`ssh-keygen` on the controller). The certificate is valid for `base_ssh_host_ca_validity_days`
(365) and re-signed when it expires within `base_ssh_host_ca_renew_days` (60), when the principals,
the CA or the host key changed.

PCP: `dstat` is a transitional package for `pcp` on Ubuntu >= 24.04 and Debian >= 13, which
starts several collector daemons and timers. `base_pcp_mode` controls them:
```
base_pcp_mode: disabled   # default: stop and mask all PCP daemons and timers, dstat keeps working
base_pcp_mode: unmanaged  # leave PCP alone (does not unmask units masked earlier)
```
The PCP tasks are tagged `base_pcp`.

Documentation and testing is still a work in progress.
