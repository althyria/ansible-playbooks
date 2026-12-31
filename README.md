# ansible-playbooks

For the machines that NixOS doesn't manage: Debian servers, and Proxmox.

| Playbook | What it does |
|---|---|
| `01-bootstrap.yaml` | updates, an `admin` user with our key, and SSH without root or passwords |
| `02-kubernetes.yaml` | everything a node needs before `kubeadm init` or `kubeadm join` |
| `03-proxmox.yaml` | updates, metrics, mail, a login that can only look, and OpenTofu's user |

A new host only has root, so its first run is different:

```
ansible-playbook 01-bootstrap.yaml -e login=root --limit kube01
ansible-playbook 02-kubernetes.yaml --limit kube01
```

All of them can run again at any time. After the first run, `--check --diff` only shows what would
change.

## Proxmox

```
ansible-playbook 03-proxmox.yaml                # set it up
ansible-playbook 03-proxmox.yaml --tags update  # install updates, and say if it needs a restart
```

It never restarts Proxmox, as that takes every guest down. Never run `01-bootstrap.yaml` on it, as
that locks root out, which Proxmox itself needs. Our guests are in
[nixos-hosts](https://github.com/althyria/nixos-hosts/tree/master/tofu).
