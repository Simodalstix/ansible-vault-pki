# ansible-vault-pki

Ansible playbook to deploy HashiCorp Vault PKI server on Rocky Linux 10.

## Setup

Copy project to controller host:
```bash
scp -r ansible-vault-pki root@192.168.100.30:/root/
```

Copy SSH key to target host:
```bash
ssh-copy-id root@192.168.100.30
```

## Execution

Run the playbook:
```bash
ansible-playbook playbooks/vault-pki.yml --ask-become-pass
```

## Access

Vault will be available at: https://192.168.100.30:8200