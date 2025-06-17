# 🎯 Guide de Personnalisation

Guide complet pour personnaliser votre déploiement selon vos besoins spécifiques.

## 🎨 Personnalisation de l'Interface Web

### 🌐 Page Web Personnalisée
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ site_title | default('Mon Site Personnalisé') }}</title>
    <style>
        :root {
            --primary-color: {{ primary_color | default('#007acc') }};
            --secondary-color: {{ secondary_color | default('#f8f9fa') }};
        }
        
        body {
            font-family: {{ font_family | default('Arial, sans-serif') }};
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            // ...existing code...
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>{{ welcome_message | default('Bienvenue sur mon site !') }}</h1>
        
        {% if show_system_info | default(true) %}
        <div class="info-card">
            <h2>📊 Informations Système</h2>
            <p><strong>Serveur :</strong> {{ ansible_hostname }}</p>
            <p><strong>OS :</strong> {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
            <p><strong>IP :</strong> {{ ansible_default_ipv4.address }}</p>
            <p><strong>Dernière mise à jour :</strong> {{ ansible_date_time.iso8601 }}</p>
        </div>
        {% endif %}
        
        {% if custom_links is defined %}
        <div class="links-section">
            <h2>🔗 Liens Utiles</h2>
            {% for link in custom_links %}
            <a href="{{ link.url }}" class="custom-link">{{ link.name }}</a>
            {% endfor %}
        </div>
        {% endif %}
    </div>
</body>
</html>
```

### 🎨 Variables de Personnalisation
```yaml
---
# Personnalisation de l'interface
site_title: "Mon Entreprise - Portail Web"
welcome_message: "Bienvenue sur notre portail d'entreprise"
primary_color: "#2c3e50"
secondary_color: "#ecf0f1"
font_family: "'Segoe UI', Tahoma, Geneva, Verdana, sans-serif"

# Affichage des informations
show_system_info: true
show_last_update: true
show_server_stats: false

# Liens personnalisés
custom_links:
  - name: "Documentation"
    url: "/docs"
  - name: "Monitoring"
    url: "/status"
  - name: "Support"
    url: "mailto:support@monentreprise.com"

# Configuration environnement
environment_name: "production"
company_name: "Mon Entreprise"
contact_email: "admin@monentreprise.com"
```

## 🔧 Personnalisation Infrastructure

### 🏗️ Modules Terraform Personnalisés
```hcl
# Custom instance module with flexible configuration

variable "instance_config" {
  description = "Instance configuration object"
  type = object({
    name          = string
    instance_type = string
    ami_filter    = string
    disk_size     = number
    additional_tags = map(string)
    user_data_template = string
    security_groups = list(string)
  })
}

# Data source for flexible AMI selection
data "aws_ami" "custom" {
  most_recent = true
  owners      = ["amazon", "099720109477", "136693071363"] # Amazon, Canonical, Debian
  
  filter {
    name   = "name"
    values = [var.instance_config.ami_filter]
  }
  
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Flexible instance resource
resource "aws_instance" "custom" {
  ami           = data.aws_ami.custom.id
  instance_type = var.instance_config.instance_type
  // ...existing code...
  
  user_data = base64encode(templatefile(
    var.instance_config.user_data_template,
    {
      hostname = var.instance_config.name
      // ...existing code...
    }
  ))
  
  tags = merge(
    {
      Name = var.instance_config.name
      Type = "custom-instance"
    },
    var.instance_config.additional_tags
  )
}
```

### 🎛️ Configuration Multi-Environnement
```hcl
# Custom environment configuration

# Environment settings
environment = "custom"
project_name = "mon-projet-special"

# Custom instance configurations
instances = {
  web-primary = {
    name          = "web-primary"
    instance_type = "t3.medium"
    ami_filter    = "debian-12-amd64-*"
    disk_size     = 30
    additional_tags = {
      Role = "primary-web"
      Backup = "daily"
    }
    user_data_template = "templates/web-server-init.sh"
    security_groups = ["web", "ssh"]
  }
  
  web-secondary = {
    name          = "web-secondary"
    instance_type = "t3.small"
    ami_filter    = "debian-12-amd64-*"
    disk_size     = 20
    additional_tags = {
      Role = "secondary-web"
      Backup = "weekly"
    }
    user_data_template = "templates/web-server-init.sh"
    security_groups = ["web", "ssh"]
  }
}

# Custom networking
vpc_cidr = "10.1.0.0/16"
enable_nat_gateway = true
enable_vpn_gateway = false

# Custom monitoring
enable_cloudwatch = true
enable_detailed_monitoring = true
log_retention_days = 14
```

## 🤖 Personnalisation Ansible

### 📦 Rôles Personnalisés
```yaml
---
- name: Install custom application stack
  include_tasks: "{{ item }}"
  loop:
    - install-dependencies.yml
    - configure-database.yml
    - deploy-application.yml
    - setup-monitoring.yml
  when: enable_custom_app | default(false)

- name: Configure custom services
  template:
    src: "{{ item.src }}"
    dest: "{{ item.dest }}"
    mode: "{{ item.mode | default('0644') }}"
  loop: "{{ custom_service_configs | default([]) }}"
  notify: restart custom services

- name: Setup custom cron jobs
  cron:
    name: "{{ item.name }}"
    minute: "{{ item.minute | default('0') }}"
    hour: "{{ item.hour | default('*') }}"
    job: "{{ item.job }}"
    user: "{{ item.user | default('root') }}"
  loop: "{{ custom_cron_jobs | default([]) }}"
```

### 🔧 Playbook Personnalisé
```yaml
---
- name: Custom application deployment
  hosts: "{{ target_hosts | default('webservers') }}"
  become: yes
  vars:
    deployment_mode: "{{ mode | default('standard') }}"
    
  pre_tasks:
    - name: Validate deployment parameters
      assert:
        that:
          - deployment_mode in ['standard', 'blue-green', 'rolling']
          - app_version is defined
        fail_msg: "Invalid deployment parameters"
    
    - name: Create deployment directory
      file:
        path: "/opt/deployments/{{ app_version }}"
        state: directory
        mode: '0755'
  
  roles:
    - { role: common, tags: ['base'] }
    - { role: custom-app, tags: ['app'], when: enable_custom_app }
    - { role: monitoring, tags: ['monitoring'], when: enable_monitoring }
  
  tasks:
    - name: Deploy application based on mode
      include_tasks: "tasks/deploy-{{ deployment_mode }}.yml"
      tags: ['deploy']
  
  post_tasks:
    - name: Verify deployment
      uri:
        url: "http://{{ ansible_default_ipv4.address }}/health"
        method: GET
        status_code: 200
      retries: 5
      delay: 10
```

## 🔌 Extensions et Plugins

### 📊 Extension Monitoring
```yaml
---
- name: Install monitoring stack
  package:
    name:
      - prometheus-node-exporter
      - grafana-agent
    state: present
  when: monitoring_type == 'prometheus'

- name: Configure Prometheus node exporter
  template:
    src: node-exporter.service.j2
    dest: /etc/systemd/system/node-exporter.service
  notify: restart node-exporter

- name: Setup custom metrics collection
  copy:
    content: |
      #!/bin/bash
      # Custom metrics script
      echo "# HELP custom_requests_total Total HTTP requests"
      echo "# TYPE custom_requests_total counter"
      echo "custom_requests_total $(grep -c "GET\|POST" /var/log/apache2/access.log)"
      
      echo "# HELP custom_disk_usage Disk usage percentage"
      echo "# TYPE custom_disk_usage gauge"
      echo "custom_disk_usage $(df / | tail -1 | awk '{print $5}' | cut -d'%' -f1)"
    dest: /usr/local/bin/custom-metrics.sh
    mode: '0755'

- name: Configure metrics collection cron
  cron:
    name: "Custom metrics collection"
    minute: "*/5"
    job: "/usr/local/bin/custom-metrics.sh > /var/lib/node_exporter/textfile_collector/custom.prom"
```

### 🔐 Extension Sécurité
```yaml
---
- name: Install ClamAV antivirus
  package:
    name:
      - clamav
      - clamav-daemon
    state: present
  when: enable_antivirus | default(false)

- name: Configure automatic security updates
  copy:
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Download-Upgradeable-Packages "1";
      APT::Periodic::AutocleanInterval "7";
      APT::Periodic::Unattended-Upgrade "1";
    dest: /etc/apt/apt.conf.d/20auto-upgrades
  when: auto_security_updates | default(true)

- name: Setup intrusion detection
  package:
    name: aide
    state: present
  when: enable_ids | default(false)

- name: Initialize AIDE database
  command: aideinit
  args:
    creates: /var/lib/aide/aide.db.new
  when: enable_ids | default(false)
```

## 🎛️ Configuration Avancée

### 🔧 Multi-Site Apache
```apache
# Multi-site Apache configuration

{% for site in websites %}
<VirtualHost *:{{ site.port | default('80') }}>
    ServerName {{ site.domain }}
    {% if site.aliases is defined %}
    {% for alias in site.aliases %}
    ServerAlias {{ alias }}
    {% endfor %}
    {% endif %}
    
    DocumentRoot {{ site.document_root | default('/var/www/' + site.name) }}
    
    # Custom logging
    ErrorLog ${APACHE_LOG_DIR}/{{ site.name }}-error.log
    CustomLog ${APACHE_LOG_DIR}/{{ site.name }}-access.log combined
    
    # Site-specific configuration
    {% if site.php_enabled | default(false) %}
    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>
    {% endif %}
    
    {% if site.ssl_enabled | default(false) %}
    SSLEngine on
    SSLCertificateFile {{ site.ssl_cert }}
    SSLCertificateKeyFile {{ site.ssl_key }}
    {% endif %}
    
    # Custom headers
    {% for header in site.custom_headers | default([]) %}
    Header always set {{ header.name }} "{{ header.value }}"
    {% endfor %}
    
    <Directory {{ site.document_root | default('/var/www/' + site.name) }}>
        Options {{ site.options | default('Indexes FollowSymLinks') }}
        AllowOverride {{ site.allow_override | default('None') }}
        Require all granted
    </Directory>
</VirtualHost>
{% endfor %}
```

### 🗄️ Configuration Base de Données
```yaml
---
- name: Install database server
  package:
    name: "{{ db_packages[database_type] }}"
    state: present
  vars:
    db_packages:
      mysql: ['mysql-server', 'python3-pymysql']
      postgresql: ['postgresql', 'python3-psycopg2']
      sqlite: ['sqlite3']

- name: Configure database
  template:
    src: "{{ database_type }}.conf.j2"
    dest: "{{ db_config_paths[database_type] }}"
  vars:
    db_config_paths:
      mysql: "/etc/mysql/mysql.conf.d/custom.cnf"
      postgresql: "/etc/postgresql/*/main/postgresql.conf"
  notify: "restart {{ database_type }}"

- name: Create application database
  mysql_db:
    name: "{{ app_database_name }}"
    state: present
  when: database_type == 'mysql'

- name: Create database user
  mysql_user:
    name: "{{ app_db_user }}"
    password: "{{ app_db_password }}"
    priv: "{{ app_database_name }}.*:ALL"
    state: present
  when: database_type == 'mysql'
```

## 📱 Templates Responsifs

### 🎨 CSS Responsive
```css
/* Responsive design for custom pages */

:root {
    --primary: #2c3e50;
    --secondary: #3498db;
    --success: #27ae60;
    --warning: #f39c12;
    --danger: #e74c3c;
    --light: #ecf0f1;
    --dark: #2c3e50;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Mobile First Approach */
@media (max-width: 768px) {
    .container {
        padding: 0 10px;
    }
    
    .info-card {
        margin: 10px 0;
        padding: 15px;
    }
    
    .system-stats {
        flex-direction: column;
    }
}

@media (min-width: 769px) {
    .system-stats {
        display: flex;
        justify-content: space-between;
    }
    
    .stat-item {
        flex: 1;
        margin: 0 10px;
    }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
    body {
        background: var(--dark);
        color: var(--light);
    }
    
    .info-card {
        background: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.2);
    }
}
```

---

**📚 Navigation :**
- [🔌 Extensions](Extensions.md) - Extensions avancées
- [💡 Exemples](Examples.md) - Exemples de personnalisation
- [📊 API Reference](API-Reference.md) - Variables de personnalisation