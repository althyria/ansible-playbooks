# ansible-playbooks

For the machines that NixOS doesn't manage, all on Debian.

| Playbook | What it does |
|---|---|
| `01-bootstrap.yaml` | updates, an `admin` user with our key, and SSH without root or passwords |
| `02-kubernetes.yaml` | everything a node needs before `kubeadm init` or `kubeadm join` |

A new host only has root, so its first run is different:

```
ansible-playbook 01-bootstrap.yaml -e login=root --limit kube01
ansible-playbook 02-kubernetes.yaml --limit kube01
```

Both can run again at any time. Add `--check --diff` to only see what would change.
