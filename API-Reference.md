# 📊 Référence API

Documentation complète des variables, outputs et APIs du projet.

## 🔧 Variables Terraform

### 🔑 Variables Obligatoires
```hcl
# AWS Credentials
variable "aws_access_key_id" {
  description = "AWS Access Key ID pour l'authentification"
  type        = string
  sensitive   = true
}

variable "aws_secret_access_key" {
  description = "AWS Secret Access Key pour l'authentification"  
  type        = string
  sensitive   = true
}

# SSH Configuration
variable "ssh_name_public_key" {
  description = "Nom du fichier de clé publique SSH"
  type        = string
  sensitive   = true
  validation {
    condition     = can(regex(".*\\.pub$", var.ssh_name_public_key))
    error_message = "Le nom du fichier doit se terminer par .pub"
  }
}
```

### ⚙️ Variables Optionnelles
```hcl
# Infrastructure
variable "aws_region" {
  description = "Région AWS pour le déploiement"
  type        = string
  default     = "eu-west-3"
  validation {
    condition = contains([
      "us-east-1", "us-west-2", "eu-west-1", 
      "eu-west-3", "eu-central-1", "ap-southeast-1"
    ], var.aws_region)
    error_message = "Région non supportée"
  }
}

variable "instance_type" {
  description = "Type d'instance EC2"
  type        = string  
  default     = "t2.micro"
  validation {
    condition = contains([
      "t2.nano", "t2.micro", "t2.small", "t2.medium",
      "t3.nano", "t3.micro", "t3.small", "t3.medium"
    ], var.instance_type)
    error_message = "Type d'instance non supporté"
  }
}

# Customization
variable "custom_tags" {
  description = "Tags personnalisés pour toutes les ressources"
  type        = map(string)
  default     = {}
}

variable "enable_monitoring" {
  description = "Activer le monitoring CloudWatch détaillé"
  type        = bool
  default     = false
}
```

## 📤 Outputs Terraform

### 🖥️ Informations Instances
```hcl
output "instances_info" {
  description = "Informations complètes des instances déployées"
  value = {
    ansible_server = {
      id                = aws_instance.ansible-tm.id
      public_ip         = aws_instance.ansible-tm.public_ip
      private_ip        = aws_instance.ansible-tm.private_ip
      public_dns        = aws_instance.ansible-tm.public_dns
      availability_zone = aws_instance.ansible-tm.availability_zone
      instance_type     = aws_instance.ansible-tm.instance_type
      ssh_command       = "ssh -i ~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")} admin@${aws_instance.ansible-tm.public_ip}"
    }
    web_server = {
      id                = aws_instance.web-apache-tm.id
      public_ip         = aws_instance.web-apache-tm.public_ip
      private_ip        = aws_instance.web-apache-tm.private_ip
      public_dns        = aws_instance.web-apache-tm.public_dns
      availability_zone = aws_instance.web-apache-tm.availability_zone
      instance_type     = aws_instance.web-apache-tm.instance_type
      web_url           = "http://${aws_instance.web-apache-tm.public_ip}"
    }
  }
}

output "connection_commands" {
  description = "Commandes de connexion SSH prêtes à utiliser"
  value = {
    ansible = "ssh -i ~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")} admin@${aws_instance.ansible-tm.public_ip}"
    web     = "ssh -i ~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")} admin@${aws_instance.web-apache-tm.public_ip}"
  }
  sensitive = true
}
```

### 🔐 Informations Sécurité
```hcl
output "security_info" {
  description = "Informations de sécurité et configuration réseau"
  value = {
    security_group_id   = aws_security_group.main.id
    security_group_name = aws_security_group.main.name
    vpc_id              = aws_security_group.main.vpc_id
    ssh_key_names = {
      main        = aws_key_pair.main.key_name
      ansible     = aws_key_pair.ansible-tm.key_name
      web_apache  = aws_key_pair.web-apache-tm.key_name
    }
  }
}
```

## 🎭 Variables Ansible

### 📋 Variables d'Inventaire
```ini
# Variables par host
[webservers]
web-server ansible_host=IP_ADDRESS ansible_user=admin

# Variables par groupe  
[webservers:vars]
ansible_ssh_private_key_file=/path/to/key
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
ansible_python_interpreter=/usr/bin/python3

# Variables globales
[all:vars]
environment=production
domain_name=example.com
backup_enabled=true
monitoring_enabled=false
```

### 🔧 Variables de Configuration
```yaml
# Variables par défaut (group_vars/all.yml)
# Apache Configuration
apache:
  version: "2.4"
  port: 80
  ssl_port: 443
  document_root: "/var/www/html"
  server_admin: "admin@{{ domain_name }}"
  modules:
    - rewrite
    - ssl
    - headers
  
# Security Configuration  
security:
  ssh_port: 22
  fail2ban_enabled: true
  ufw_enabled: true
  automatic_updates: true
  
# Monitoring Configuration
monitoring:
  enabled: false
  retention_days: 30
  alert_email: "admin@example.com"
```

## 🔌 API Extensions

### 📊 Monitoring API
```php
<?php
// filepath: /var/www/html/api/system.php
// API système pour monitoring

header('Content-Type: application/json');
header('Access-Control-Allow-Origin: *');

class SystemAPI {
    public function getStatus() {
        return [
            'status' => 'ok',
            'timestamp' => date('c'),
            'services' => $this->getServices(),
            'resources' => $this->getResources(),
            'version' => $this->getVersion()
        ];
    }
    
    private function getServices() {
        $services = ['apache2', 'ssh', 'fail2ban'];
        $status = [];
        
        foreach ($services as $service) {
            $output = shell_exec("systemctl is-active $service 2>/dev/null");
            $status[$service] = [
                'active' => trim($output) === 'active',
                'status' => trim($output)
            ];
        }
        
        return $status;
    }
    
    private function getResources() {
        return [
            'cpu' => sys_getloadavg()[0],
            'memory' => memory_get_usage(true),
            'disk' => disk_free_space("/") / disk_total_space("/") * 100
        ];
    }
    
    private function getVersion() {
        return '1.0.0';
    }
}

$api = new SystemAPI();
echo json_encode($api->getStatus(), JSON_PRETTY_PRINT);
?>
```

### 🔍 Health Check API
```bash
# filepath: /usr/local/bin/health-check
#!/bin/bash
# Script de health check avec sortie JSON

check_service() {
    local service=$1
    systemctl is-active --quiet $service
    echo "\"$service\": {\"active\": $([[ $? -eq 0 ]] && echo true || echo false)}"
}

cat << EOF
{
  "timestamp": "$(date -Iseconds)",
  "hostname": "$(hostname)",
  "uptime": $(cat /proc/uptime | cut -d' ' -f1),
  "services": {
    $(check_service apache2),
    $(check_service ssh),
    $(check_service fail2ban)
  },
  "resources": {
    "cpu_usage": $(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1),
    "memory_usage": $(free | grep Mem | awk '{printf "%.1f", $3/$2 * 100.0}'),
    "disk_usage": $(df / | tail -1 | awk '{print $5}' | cut -d'%' -f1)
  }
}
EOF
```

## 📋 Hooks et Callbacks

### 🔄 Terraform Hooks
```hcl
# Pre-deployment validation
data "external" "validation" {
  program = ["bash", "${path.module}/scripts/validate.sh"]
  
  query = {
    environment = var.environment
    region      = var.aws_region
  }
}

# Post-deployment notification
resource "null_resource" "notification" {
  depends_on = [aws_instance.web-apache-tm]
  
  provisioner "local-exec" {
    command = "curl -X POST ${var.webhook_url} -d '{\"status\":\"deployed\",\"instances\":${jsonencode(local.instance_ips)}}'"
    when    = create
  }
  
  provisioner "local-exec" {
    command = "curl -X POST ${var.webhook_url} -d '{\"status\":\"destroyed\"}'"
    when    = destroy
  }
}
```

### 🎭 Ansible Hooks
```yaml
# Pre-task hooks
- name: Pre-deployment validation
  uri:
    url: "{{ validation_endpoint }}"
    method: POST
    body_format: json
    body:
      environment: "{{ environment }}"
      timestamp: "{{ ansible_date_time.iso8601 }}"
  delegate_to: localhost
  run_once: true

# Post-task notifications
- name: Notify deployment completion
  mail:
    to: "{{ notification_email }}"
    subject: "Deployment completed on {{ ansible_hostname }}"
    body: |
      Deployment completed successfully:
      - Host: {{ ansible_hostname }}
      - Time: {{ ansible_date_time.iso8601 }}
      - Services: {{ ansible_facts.services.keys() | list }}
  delegate_to: localhost
  when: notify_on_completion | default(false)
```

## 🔧 Configuration Schema

### 📝 Terraform Variables Schema
```json
{
  "required": [
    "aws_access_key_id",
    "aws_secret_access_key", 
    "ssh_name_public_key"
  ],
  "properties": {
    "aws_region": {
      "type": "string",
      "enum": ["us-east-1", "us-west-2", "eu-west-1", "eu-west-3"],
      "default": "eu-west-3"
    },
    "instance_type": {
      "type": "string",
      "pattern": "^t[23]\\.(nano|micro|small|medium|large)$",
      "default": "t2.micro"
    },
    "disk_size": {
      "type": "integer",
      "minimum": 8,
      "maximum": 30,
      "default": 20
    }
  }
}
```

### 📊 Ansible Variables Schema
```yaml
# Schema validation pour variables Ansible
apache_config:
  type: dict
  required: false
  schema:
    port:
      type: integer
      min: 1
      max: 65535
      default: 80
    modules:
      type: list
      schema:
        type: string
        allowed: ['rewrite', 'ssl', 'headers', 'deflate']

security_config:
  type: dict
  required: false
  schema:
    fail2ban_enabled:
      type: boolean
      default: true
    ssh_port:
      type: integer
      min: 1
      max: 65535
      default: 22
```

---

**📚 Navigation :**
- [💡 Exemples](Examples.md) - Exemples d'utilisation des APIs
- [❓ FAQ](FAQ.md) - Questions sur les APIs
- [📖 Glossaire](Glossary.md) - Définitions techniques