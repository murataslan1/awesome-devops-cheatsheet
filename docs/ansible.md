# 📜 Ansible

[← Back to Main](../README.md)

## Quick Reference

| Command | Purpose |
|---------|---------|
| `ansible all -m ping` | Test connectivity |
| `ansible-playbook playbook.yml` | Run playbook |
| `ansible-playbook -C playbook.yml` | Dry run (check mode) |
| `ansible-inventory --list` | View inventory |
| `ansible-vault encrypt file.yml` | Encrypt file |

---

## Inventory

### Static Inventory (hosts.ini)

```ini
[webservers]
web1.example.com
web2.example.com ansible_host=192.168.1.10

[dbservers]
db1.example.com ansible_user=postgres

[production:children]
webservers
dbservers

[production:vars]
ansible_ssh_private_key_file=~/.ssh/prod_key
```

### Dynamic Inventory

```bash
# AWS EC2
ansible-inventory -i aws_ec2.yml --list

# Kubernetes
ansible-inventory -i kubernetes.yml --list
```

---

## Playbook Structure

```yaml
# playbook.yml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  vars:
    http_port: 80
    max_clients: 200

  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Copy nginx config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx

    - name: Ensure nginx is running
      service:
        name: nginx
        state: started
        enabled: yes

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## Directory Structure

```
project/
├── ansible.cfg
├── inventory/
│   ├── production/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   │       ├── all.yml
│   │       └── webservers.yml
│   └── staging/
├── roles/
│   ├── common/
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   ├── templates/
│   │   └── defaults/main.yml
│   └── nginx/
├── playbooks/
│   ├── site.yml
│   └── webservers.yml
└── group_vars/
    └── all.yml
```

---

## Common Modules

### Package Management

```yaml
# apt (Debian/Ubuntu)
- apt:
    name: "{{ packages }}"
    state: present
    update_cache: yes
  vars:
    packages:
      - nginx
      - curl

# yum (RHEL/CentOS)
- yum:
    name: httpd
    state: latest
```

### Files & Templates

```yaml
# Copy file
- copy:
    src: app.conf
    dest: /etc/app/app.conf
    owner: root
    mode: '0644'

# Template with variables
- template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    validate: nginx -t -c %s

# Create directory
- file:
    path: /var/app/data
    state: directory
    owner: app
    mode: '0755'

# Download file
- get_url:
    url: https://example.com/file.tar.gz
    dest: /tmp/file.tar.gz
    checksum: sha256:abc123...
```

### Services

```yaml
- systemd:
    name: nginx
    state: started
    enabled: yes
    daemon_reload: yes
```

### Users & Groups

```yaml
- user:
    name: deploy
    groups: docker,sudo
    shell: /bin/bash
    create_home: yes
    generate_ssh_key: yes
```

---

## Vault (Secrets)

```bash
# Create encrypted file
ansible-vault create secrets.yml

# Encrypt existing file
ansible-vault encrypt secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# Decrypt
ansible-vault decrypt secrets.yml

# Run playbook with vault
ansible-playbook playbook.yml --ask-vault-pass
ansible-playbook playbook.yml --vault-password-file=.vault_pass
```

---

## Best Practices

| Practice | Why |
|----------|-----|
| **Idempotent tasks** | Safe to run multiple times |
| **Use handlers** | Restart only when changed |
| **Tags for selective runs** | Faster development |
| **Vault for secrets** | Security |
| **Roles for reusability** | DRY principle |
| **Check mode first** | Validate before apply |

---

[← Back to Main](../README.md) | [Previous: Terraform](terraform.md) | [Next: Linux →](linux.md)
