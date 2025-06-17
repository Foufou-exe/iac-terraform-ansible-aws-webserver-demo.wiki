# 💡 Exemples d'Utilisation

Collection d'exemples pratiques pour différents cas d'usage.

## 🚀 Exemples de Déploiement

### 🌐 Déploiement Multi-Sites
```yaml
# Configuration pour héberger plusieurs sites web

# Sites web à déployer
websites = [
  {
    name = "site-corporate"
    domain = "corporate.example.com"
    document_root = "/var/www/corporate"
    ssl_enabled = true
    php_enabled = false
  },
  {
    name = "site-blog"
    domain = "blog.example.com"
    document_root = "/var/www/blog"
    ssl_enabled = true
    php_enabled = true
  },
  {
    name = "site-api"
    domain = "api.example.com"
    document_root = "/var/www/api"
    ssl_enabled = true
    php_enabled = true
    custom_headers = [
      { name = "Access-Control-Allow-Origin", value = "*" },
      { name = "Content-Type", value = "application/json" }
    ]
  }
]

# Configuration infrastructure
instance_type = "t3.small"
disk_size = 30
enable_monitoring = true
enable_backup = true
```

### 🏢 Déploiement Entreprise
```hcl
# Configuration entreprise avec haute disponibilité

module "web_cluster" {
  source = "../../terraform/modules/web-cluster"
  
  cluster_config = {
    instance_count = 3
    instance_type = "t3.medium"
    load_balancer = true
    auto_scaling = true
    health_checks = true
  }
  
  security_config = {
    ssl_required = true
    waf_enabled = true
    vpc_endpoints = true
    private_subnets = true
  }
  
  monitoring_config = {
    cloudwatch = true
    alerting = true
    log_retention = 90
    backup_schedule = "daily"
  }
}
```

## 🔧 Exemples Ansible

### 📦 Déploiement Application PHP
```yaml
---
- name: Deploy PHP application
  hosts: webservers
  become: yes
  vars:
    app_name: "my-php-app"
    app_version: "{{ version | default('latest') }}"
    app_env: "{{ environment | default('production') }}"
    
  tasks:
    - name: Install PHP and extensions
      package:
        name:
          - php8.1
          - php8.1-mysql
          - php8.1-curl
          - php8.1-json
          - php8.1-mbstring
          - composer
        state: present
    
    - name: Create application directory
      file:
        path: "/var/www/{{ app_name }}"
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'
    
    - name: Download application
      git:
        repo: "https://github.com/company/{{ app_name }}.git"
        dest: "/var/www/{{ app_name }}"
        version: "{{ app_version }}"
        force: yes
      notify: restart apache
    
    - name: Install PHP dependencies
      composer:
        command: install
        working_dir: "/var/www/{{ app_name }}"
        no_dev: "{{ app_env == 'production' }}"
    
    - name: Configure application
      template:
        src: app-config.php.j2
        dest: "/var/www/{{ app_name }}/config/config.php"
        owner: www-data
        group: www-data
        mode: '0644'
```

### 🗄️ Configuration Base de Données
```yaml
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\examples\database\setup-mysql.yml
---
- name: Setup MySQL with application database
  hosts: database_servers
  become: yes
  
  vars:
    mysql_databases:
      - name: "{{ app_database }}"
        encoding: utf8mb4
        collation: utf8mb4_unicode_ci
    
    mysql_users:
      - username: "{{ app_db_user }}"
        password: "{{ app_db_password }}"
        database: "{{ app_database }}"
        privileges: "SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,INDEX,ALTER"
        host: "%"
  
  roles:
    - mysql-extension
  
  post_tasks:
    - name: Import database schema
      mysql_db:
        name: "{{ app_database }}"
        state: import
        target: "/tmp/schema.sql"
      when: import_schema | default(false)
    
    - name: Run database migrations
      command: php /var/www/{{ app_name }}/migrate.php
      when: run_migrations | default(false)
```

## 🔐 Exemples Sécurité

### 🛡️ Configuration Sécurité Avancée
```yaml
---
- name: Security hardening playbook
  hosts: all
  become: yes
  
  vars:
    security_level: "high"  # low, medium, high, paranoid
    
  tasks:
    - name: Install security tools
      package:
        name:
          - fail2ban
          - ufw
          - aide
          - rkhunter
          - clamav
        state: present
      when: security_level in ['high', 'paranoid']
    
    - name: Configure strict SSH
      blockinfile:
        path: /etc/ssh/sshd_config
        block: |
          # Strict security settings
          Protocol 2
          PermitRootLogin no
          PasswordAuthentication no
          PubkeyAuthentication yes
          MaxAuthTries 2
          ClientAliveInterval 300
          ClientAliveCountMax 2
          AllowUsers {{ ansible_user }}
        backup: yes
      notify: restart ssh
      when: security_level == 'paranoid'
    
    - name: Setup intrusion detection
      cron:
        name: "AIDE integrity check"
        hour: "2"
        minute: "0"
        job: "/usr/bin/aide --check"
        user: root
      when: security_level in ['high', 'paranoid']
```

### 🔍 Monitoring Sécuritaire
```bash
#!/bin/bash
# Audit de sécurité automatisé

REPORT_FILE="/tmp/security-audit-$(date +%Y%m%d).txt"

echo "=== AUDIT DE SÉCURITÉ ===" > "$REPORT_FILE"
echo "Date: $(date)" >> "$REPORT_FILE"
echo "Host: $(hostname)" >> "$REPORT_FILE"
echo "" >> "$REPORT_FILE"

# Vérification des utilisateurs
echo "=== UTILISATEURS SYSTÈME ===" >> "$REPORT_FILE"
echo "Utilisateurs avec UID 0:" >> "$REPORT_FILE"
awk -F: '$3 == 0 {print $1}' /etc/passwd >> "$REPORT_FILE"

echo "" >> "$REPORT_FILE"
echo "Utilisateurs pouvant se connecter:" >> "$REPORT_FILE"
grep -v '/nologin\|/false' /etc/passwd | cut -d: -f1 >> "$REPORT_FILE"

# Vérification des permissions
echo "" >> "$REPORT_FILE"
echo "=== FICHIERS SENSIBLES ===" >> "$REPORT_FILE"
echo "Fichiers world-writable:" >> "$REPORT_FILE"
find / -type f -perm -002 2>/dev/null | head -20 >> "$REPORT_FILE"

# Vérification des services
echo "" >> "$REPORT_FILE"
echo "=== SERVICES ACTIFS ===" >> "$REPORT_FILE"
systemctl list-units --type=service --state=active >> "$REPORT_FILE"

# Vérification réseau
echo "" >> "$REPORT_FILE"
echo "=== CONNEXIONS RÉSEAU ===" >> "$REPORT_FILE"
netstat -tuln >> "$REPORT_FILE"

echo "Audit terminé. Rapport: $REPORT_FILE"
```

## 🔄 Exemples CI/CD

### 🚀 Pipeline GitLab CI
```yaml
stages:
  - validate
  - plan
  - deploy
  - test

variables:
  TF_ROOT: terraform
  ANSIBLE_ROOT: ansible

validate:
  stage: validate
  image: hashicorp/terraform:latest
  script:
    - cd $TF_ROOT
    - terraform init -backend=false
    - terraform validate
    - terraform fmt -check
  rules:
    - changes:
        - terraform/**/*

plan:
  stage: plan
  image: hashicorp/terraform:latest
  script:
    - cd $TF_ROOT
    - terraform init
    - terraform plan -out=tfplan
  artifacts:
    paths:
      - $TF_ROOT/tfplan
    expire_in: 1 hour
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy:
  stage: deploy
  image: hashicorp/terraform:latest
  script:
    - cd $TF_ROOT
    - terraform init
    - terraform apply -auto-approve tfplan
  dependencies:
    - plan
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual

ansible_deploy:
  stage: deploy
  image: willhallonline/ansible:latest
  script:
    - cd $ANSIBLE_ROOT
    - ansible-galaxy install -r requirements.yml
    - ansible-playbook -i inventory/production site.yml
  dependencies:
    - deploy
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual

integration_test:
  stage: test
  image: alpine:latest
  script:
    - apk add --no-cache curl
    - curl -f http://$WEB_SERVER_IP || exit 1
    - curl -f http://$WEB_SERVER_IP/health || exit 1
  dependencies:
    - ansible_deploy
```

## 📊 Exemples Monitoring

### 📈 Dashboard Grafana
```json
{
  "dashboard": {
    "id": null,
    "title": "Infrastructure Monitoring",
    "panels": [
      {
        "title": "CPU Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "100 - (avg by (instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "{{instance}}"
          }
        ]
      },
      {
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100",
            "legendFormat": "{{instance}}"
          }
        ]
      },
      {
        "title": "Apache Requests",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(apache_requests_total[5m])",
            "legendFormat": "{{instance}}"
          }
        ]
      }
    ]
  }
}
```

### 🔔 Alertes Prometheus
```yaml
groups:
  - name: infrastructure.rules
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is above 80% for more than 5 minutes"
      
      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
      
      - alert: DiskSpaceLow
        expr: (1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100 > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Disk space low on {{ $labels.instance }}"
      
      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.job }} down"
```

## 🧪 Exemples de Tests

### ✅ Tests d'Infrastructure
```bash
#!/bin/bash
# Tests d'infrastructure automatisés

# ...existing code...

run_test() {
    local test_name="$1"
    local test_command="$2"
    
    echo -n "Testing $test_name... "
    if eval "$test_command" >/dev/null 2>&1; then
        echo "✅ PASS"
        return 0
    else
        echo "❌ FAIL"
        return 1
    fi
}

# Tests de connectivité
run_test "SSH connectivity" "timeout 10 ssh -o ConnectTimeout=5 admin@$SERVER_IP 'echo test'"
run_test "HTTP response" "curl -f -s http://$SERVER_IP"
run_test "HTTPS response" "curl -f -s -k https://$SERVER_IP"

# Tests de services
run_test "Apache service" "ssh admin@$SERVER_IP 'systemctl is-active apache2'"
run_test "SSH service" "ssh admin@$SERVER_IP 'systemctl is-active ssh'"
run_test "Fail2Ban service" "ssh admin@$SERVER_IP 'systemctl is-active fail2ban'"

# Tests de performance
run_test "Response time < 2s" "curl -w '%{time_total}' -s -o /dev/null http://$SERVER_IP | awk '{exit \$1 > 2}'"

echo "Tests completed!"
```

---

**📚 Navigation :**
- [📊 API Reference](API-Reference.md) - Référence complète des APIs
- [❓ FAQ](FAQ.md) - Questions fréquentes
- [📖 Glossaire](Glossary.md) - Définitions des termes