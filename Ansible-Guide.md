# 🤖 Guide Ansible

Guide complet pour comprendre et maîtriser la configuration Ansible de ce projet.

## 🎯 Introduction à Ansible

### 🔧 Architecture Ansible
```
┌─────────────────┐    SSH    ┌─────────────────┐
│ Control Node    │ ────────▶ │ Managed Node    │
│ (Ansible Server)│           │ (Web Server)    │
│                 │           │                 │
│ • Playbooks     │           │ • Apache2       │
│ • Inventory     │           │ • Services      │
│ • Modules       │           │ • Configuration │
└─────────────────┘           └─────────────────┘
```

### 📁 Structure Ansible
```
ansible/
├── playbook.yml         # Playbook principal
├── host.ini.tpl        # Template d'inventaire
├── host.ini            # Inventaire généré
├── roles/              # Rôles personnalisés
│   └── apache/
│       ├── tasks/
│       ├── handlers/
│       ├── templates/
│       └── vars/
└── group_vars/         # Variables par groupe
    └── webservers.yml
```

## 📋 Playbook Principal Détaillé

### 🎬 playbook.yml - Analyse Complète
```yaml
# filepath: ansible/playbook.yml
---
- name: Installation et configuration d'Apache2 sur Debian 12
  hosts: webservers                    # Cible les serveurs web
  become: yes                          # Privilèges sudo
  vars:
    apache_port: 80
    document_root: /var/www/html
    
  tasks:
    # Gestion des packages
    - name: Mise à jour du cache des paquets
      apt:
        update_cache: yes
        cache_valid_time: 3600         # Cache valide 1h
      tags: [packages, setup]

    - name: Installation d'Apache2
      apt:
        name: apache2
        state: present
      notify: restart apache2           # Trigger handler
      tags: [packages, apache]

    # Gestion des services
    - name: Démarrage et activation d'Apache2
      systemd:
        name: apache2
        state: started
        enabled: yes                   # Auto-start au boot
      tags: [services, apache]

    # Configuration personnalisée
    - name: Création d'une page d'accueil personnalisée
      template:
        src: index.html.j2
        dest: "{{ document_root }}/index.html"
        owner: www-data
        group: www-data
        mode: '0644'
      notify: reload apache2
      tags: [config, web]

  handlers:
    - name: restart apache2
      systemd:
        name: apache2
        state: restarted

    - name: reload apache2
      systemd:
        name: apache2
        state: reloaded
```

### 🏷️ Tags et Organisation
```bash
# Exécution par tags
ansible-playbook -i host.ini playbook.yml --tags "packages"
ansible-playbook -i host.ini playbook.yml --tags "config,web"
ansible-playbook -i host.ini playbook.yml --skip-tags "packages"

# Mode check (dry-run)
ansible-playbook -i host.ini playbook.yml --check

# Mode verbose
ansible-playbook -i host.ini playbook.yml -vvv
```

## 📦 Inventaire et Variables

### 🗂️ host.ini - Configuration Avancée
```ini
# filepath: ansible/host.ini
[webservers]
web-apache-tm ansible_host=35.180.120.78 ansible_user=admin

[webservers:vars]
ansible_ssh_private_key_file=/home/admin/.ssh/web-apache-tm-key
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
ansible_python_interpreter=/usr/bin/python3

[all:vars]
# Variables globales
apache_version=2.4
php_version=8.1
mysql_version=8.0

# Environnement
environment=production
domain_name=example.com
```

### 📊 Variables par Groupe
```yaml
# filepath: ansible/group_vars/webservers.yml
---
# Configuration Apache
apache:
  port: 80
  ssl_port: 443
  document_root: /var/www/html
  log_level: warn
  modules:
    - rewrite
    - ssl
    - headers

# Configuration SSL
ssl:
  enabled: true
  cert_path: /etc/ssl/certs
  key_path: /etc/ssl/private

# Sécurité
security:
  fail2ban: true
  ufw: true
  ssh_port: 22
  allowed_ips:
    - "0.0.0.0/0"  # À restreindre en production
```

## 🎭 Rôles Ansible

### 📂 Structure d'un Rôle
```
roles/apache/
├── tasks/
│   ├── main.yml        # Tâches principales
│   ├── install.yml     # Installation
│   ├── configure.yml   # Configuration
│   └── security.yml    # Sécurité
├── handlers/
│   └── main.yml        # Handlers
├── templates/
│   ├── apache2.conf.j2
│   ├── site.conf.j2
│   └── index.html.j2
├── files/
│   └── static-files/
├── vars/
│   └── main.yml        # Variables du rôle
├── defaults/
│   └── main.yml        # Variables par défaut
└── meta/
    └── main.yml        # Métadonnées du rôle
```

### 🎯 Rôle Apache Complet
```yaml
# filepath: ansible/roles/apache/tasks/main.yml
---
- name: Include OS-specific variables
  include_vars: "{{ ansible_os_family }}.yml"

- import_tasks: install.yml
  tags: [apache, install]

- import_tasks: configure.yml
  tags: [apache, config]

- import_tasks: security.yml
  tags: [apache, security]
  when: apache_security_enabled | default(true)

# filepath: ansible/roles/apache/tasks/install.yml
---
- name: Install Apache packages
  package:
    name: "{{ apache_packages }}"
    state: present
  notify: restart apache

- name: Install additional modules
  package:
    name: "{{ item }}"
    state: present
  loop: "{{ apache_modules | default([]) }}"
  notify: restart apache

# filepath: ansible/roles/apache/handlers/main.yml
---
- name: restart apache
  service:
    name: "{{ apache_service_name }}"
    state: restarted

- name: reload apache
  service:
    name: "{{ apache_service_name }}"
    state: reloaded
```

## 🔧 Modules Ansible Avancés

### 📦 Module Package Management
```yaml
# Installation avec gestion des dépendances
- name: Install web stack
  package:
    name:
      - apache2
      - php8.1
      - php8.1-mysql
      - mysql-server
    state: present
  tags: [packages]

# Installation depuis un PPA
- name: Add PHP PPA
  apt_repository:
    repo: ppa:ondrej/php
    state: present
  when: ansible_distribution == 'Ubuntu'

# Installation depuis un fichier .deb
- name: Install custom package
  apt:
    deb: /tmp/custom-package.deb
```

### 🔐 Module User Management
```yaml
# Création d'utilisateurs
- name: Create web user
  user:
    name: webuser
    group: www-data
    shell: /bin/bash
    home: /home/webuser
    create_home: yes
    state: present

# Gestion des clés SSH
- name: Add SSH keys for web user
  authorized_key:
    user: webuser
    key: "{{ item }}"
    state: present
  loop: "{{ web_user_ssh_keys }}"
```

### 🗂️ Module File Management
```yaml
# Copie de fichiers avec template
- name: Configure Apache virtual host
  template:
    src: vhost.conf.j2
    dest: /etc/apache2/sites-available/{{ site_name }}.conf
    owner: root
    group: root
    mode: '0644'
    backup: yes
  notify: reload apache

# Synchronisation de répertoires
- name: Sync web content
  synchronize:
    src: /local/web/content/
    dest: /var/www/html/
    delete: yes
    rsync_opts:
      - "--exclude=.git"
```

## 🔄 Playbooks Avancés

### 🎯 Playbook Multi-Rôles
```yaml
# filepath: ansible/site.yml
---
- name: Setup web infrastructure
  hosts: webservers
  become: yes
  
  pre_tasks:
    - name: Update package cache
      package:
        update_cache: yes
      tags: [always]
  
  roles:
    - role: common
      tags: [common]
    - role: security
      tags: [security]
    - role: apache
      tags: [apache]
    - role: monitoring
      tags: [monitoring]
      when: monitoring_enabled | default(false)
  
  post_tasks:
    - name: Verify services are running
      service:
        name: "{{ item }}"
        state: started
      loop:
        - apache2
        - ssh
      tags: [verify]
```

### 🔁 Playbook avec Boucles
```yaml
# Déploiement multiple sites
- name: Deploy multiple websites
  hosts: webservers
  become: yes
  
  vars:
    websites:
      - name: site1
        domain: site1.example.com
        port: 80
      - name: site2
        domain: site2.example.com
        port: 8080
  
  tasks:
    - name: Create website directories
      file:
        path: "/var/www/{{ item.name }}"
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'
      loop: "{{ websites }}"
    
    - name: Configure virtual hosts
      template:
        src: vhost.conf.j2
        dest: "/etc/apache2/sites-available/{{ item.name }}.conf"
      loop: "{{ websites }}"
      notify: reload apache
```

## 🧪 Tests et Validation

### ✅ Module Assert pour Tests
```yaml
# Tests de validation
- name: Validate web service
  uri:
    url: "http://{{ ansible_default_ipv4.address }}"
    method: GET
    status_code: 200
  register: web_check

- name: Assert web service is responding
  assert:
    that:
      - web_check.status == 200
      - "'Apache' in web_check.content"
    fail_msg: "Web service is not responding correctly"
    success_msg: "Web service validation passed"

# Test de connectivité
- name: Test database connection
  command: mysql -u {{ db_user }} -p{{ db_password }} -e "SELECT 1"
  register: db_test
  failed_when: db_test.rc != 0
  no_log: true  # Ne pas logger les mots de passe
```

### 🔍 Module Debug et Monitoring
```yaml
# Debug d'informations système
- name: Display system information
  debug:
    msg: |
      Hostname: {{ ansible_hostname }}
      OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
      IP: {{ ansible_default_ipv4.address }}
      Memory: {{ ansible_memtotal_mb }}MB
      CPU: {{ ansible_processor_count }} cores

# Collecte de faits personnalisés
- name: Gather service facts
  service_facts:

- name: Show Apache status
  debug:
    var: ansible_facts.services['apache2.service']
```

## 🛡️ Sécurité avec Ansible

### 🔐 Ansible Vault
```bash
# Créer un fichier chiffré
ansible-vault create secrets.yml

# Éditer un fichier chiffré
ansible-vault edit secrets.yml

# Chiffrer un fichier existant
ansible-vault encrypt passwords.yml

# Déchiffrer
ansible-vault decrypt passwords.yml

# Utilisation dans playbook
ansible-playbook -i inventory playbook.yml --ask-vault-pass
```

```yaml
# Utilisation de variables chiffrées
# secrets.yml (chiffré)
db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          66386439653364336464...

# Dans le playbook
- name: Configure database
  mysql_user:
    name: "{{ db_user }}"
    password: "{{ db_password }}"
    state: present
  vars_files:
    - secrets.yml
```

### 🛡️ Sécurisation SSH
```yaml
# Configuration SSH sécurisée
- name: Secure SSH configuration
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
    backup: yes
  loop:
    - { regexp: '^PermitRootLogin', line: 'PermitRootLogin no' }
    - { regexp: '^PasswordAuthentication', line: 'PasswordAuthentication no' }
    - { regexp: '^Port', line: 'Port 2222' }
  notify: restart ssh
```

## 🚀 Optimisation et Performance

### ⚡ Optimisation Ansible
```yaml
# ansible.cfg
[defaults]
host_key_checking = False
pipelining = True
forks = 10
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
control_path_dir = /tmp/.ansible-cp
```

### 📊 Parallélisation
```yaml
# Exécution en parallèle
- name: Update all servers
  hosts: all
  strategy: free  # Chaque host va à son rythme
  
  tasks:
    - name: Update packages
      package:
        name: "*"
        state: latest

# Limitation de parallélisme
- name: Critical updates
  hosts: webservers
  serial: 1  # Un serveur à la fois
  max_fail_percentage: 0  # Arrêt si échec
```

---

**📚 Navigation :**
- [🔐 Sécurité](Security.md) - Sécurisation complète
- [🔄 Maintenance](Maintenance.md) - Maintenance avec Ansible
- [💡 Exemples](Examples.md) - Exemples de playbooks avancés
