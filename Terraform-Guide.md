# 📜 Guide Terraform

Guide complet pour comprendre et maîtriser la configuration Terraform de ce projet.

## 🎯 Introduction à Terraform

### 🔧 Concepts Fondamentaux
```hcl
# Infrastructure as Code (IaC)
# - Configuration déclarative
# - Gestion d'état
# - Planification des changements
# - Provisioning automatisé
```

### 📁 Structure du Projet
```
terraform/
├── main.tf              # Ressources principales
├── variables.tf         # Définitions des variables
├── outputs.tf          # Sorties du déploiement
├── providers.tf        # Configuration des providers
├── resources.tf        # Ressources EC2 et TLS
├── terraform.tfvars    # Valeurs des variables
└── ansible/            # Fichiers Ansible
    ├── playbook.yml
    └── host.ini.tpl
```

## 📋 Fichiers Terraform Détaillés

### 🔌 providers.tf - Configuration des Providers
```hcl
# Providers requis et leurs versions
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.100.0"    # Version fixe pour la stabilité
    }
    tls = {
      source  = "hashicorp/tls"
      version = "4.1.0"      # Génération clés SSH
    }
    null = {
      source  = "hashicorp/null"
      version = "3.2.4"      # Ressources utilitaires
    }
  }
}

# Configuration AWS Provider
provider "aws" {
  access_key = var.aws_access_key_id
  secret_key = var.aws_secret_access_key
  region     = var.aws_region
}
```

### 📊 variables.tf - Gestion des Variables
```hcl
# Types de variables supportés
variable "string_example" {
  description = "Exemple de variable string"
  type        = string
  default     = "valeur-par-defaut"
  sensitive   = false
  
  validation {
    condition     = length(var.string_example) > 0
    error_message = "La variable ne peut pas être vide."
  }
}

variable "number_example" {
  description = "Exemple de variable numérique"
  type        = number
  default     = 10
  
  validation {
    condition     = var.number_example >= 8 && var.number_example <= 30
    error_message = "La valeur doit être entre 8 et 30."
  }
}

variable "list_example" {
  description = "Exemple de liste"
  type        = list(string)
  default     = ["item1", "item2"]
}

variable "map_example" {
  description = "Exemple de map"
  type        = map(string)
  default     = {
    environment = "dev"
    project     = "myproject"
  }
}
```

### 🏗️ main.tf - Ressources Principales
```hcl
# Data Source pour récupérer l'AMI Debian
data "aws_ami" "main" {
  most_recent = true
  owners      = ["136693071363"]  # Compte officiel Debian

  filter {
    name   = "name"
    values = ["debian-12-amd64-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Security Group avec règles détaillées
resource "aws_security_group" "main" {
  name_prefix = var.aws_security_group_prefix_name
  description = "Security group for Ansible and Web servers"

  # Règle SSH avec possibilité de restriction
  dynamic "ingress" {
    for_each = var.allowed_ssh_cidrs
    content {
      from_port   = 22
      to_port     = 22
      protocol    = "tcp"
      cidr_blocks = [ingress.value]
    }
  }

  # Règles HTTP et HTTPS
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Règle ICMP pour diagnostics
  ingress {
    from_port   = -1
    to_port     = -1
    protocol    = "icmp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Tout le trafic sortant autorisé
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = var.aws_security_name
    Environment = var.environment
    Project     = var.project_name
  }
}
```

### 📤 outputs.tf - Sorties Structurées
```hcl
# Outputs avec formatage pour lisibilité
output "deployment_info" {
  description = "Informations complètes du déploiement"
  value = {
    region         = var.aws_region
    timestamp      = timestamp()
    instances_info = {
      ansible = {
        id          = aws_instance.ansible-tm.id
        public_ip   = aws_instance.ansible-tm.public_ip
        private_ip  = aws_instance.ansible-tm.private_ip
        ssh_command = "ssh -i ~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")} ${var.ssh_user}@${aws_instance.ansible-tm.public_ip}"
      }
      web = {
        id          = aws_instance.web-apache-tm.id
        public_ip   = aws_instance.web-apache-tm.public_ip
        private_ip  = aws_instance.web-apache-tm.private_ip
        ssh_command = "ssh -i ~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")} ${var.ssh_user}@${aws_instance.web-apache-tm.public_ip}"
        web_url     = "http://${aws_instance.web-apache-tm.public_ip}"
      }
    }
  }
}

# Output conditionnel
output "monitoring_urls" {
  description = "URLs de monitoring si activé"
  value = var.enable_monitoring ? {
    cloudwatch = "https://console.aws.amazon.com/cloudwatch/home?region=${var.aws_region}"
    logs       = "https://console.aws.amazon.com/cloudwatch/home?region=${var.aws_region}#logsV2:log-groups"
  } : null
}
```

## 🔧 Techniques Terraform Avancées

### 🔄 Boucles et Conditions
```hcl
# Count pour créer plusieurs ressources similaires
resource "aws_instance" "web_servers" {
  count         = var.web_server_count
  ami           = data.aws_ami.main.id
  instance_type = var.instance_type
  
  tags = {
    Name = "${var.name_machine_prefix}-web-${count.index + 1}"
  }
}

# For_each pour ressources avec clés
resource "aws_instance" "servers" {
  for_each = var.server_config
  
  ami           = data.aws_ami.main.id
  instance_type = each.value.instance_type
  
  tags = {
    Name = "${var.name_machine_prefix}-${each.key}"
    Type = each.value.type
  }
}

# Conditional resources
resource "aws_cloudwatch_log_group" "app_logs" {
  count = var.enable_logging ? 1 : 0
  name  = "/aws/ec2/${var.project_name}"
}
```

### 📝 Templates et Fonctions
```hcl
# Template file pour configuration dynamique
resource "local_file" "ansible_inventory" {
  content = templatefile("${path.module}/templates/inventory.tpl", {
    web_servers = aws_instance.web_servers[*].public_ip
    ansible_user = var.ssh_user
    ssh_key_path = "~/.ssh/${replace(var.ssh_name_public_key, ".pub", "")}"
  })
  filename = "${path.module}/ansible/inventory"
}

# Utilisation de fonctions Terraform
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
    CreatedAt   = formatdate("YYYY-MM-DD", timestamp())
  }
  
  instance_names = [
    for i in range(var.instance_count) : 
    "${var.name_machine_prefix}-${i + 1}"
  ]
  
  security_group_rules = {
    ssh   = { port = 22, cidr = var.admin_cidrs }
    http  = { port = 80, cidr = ["0.0.0.0/0"] }
    https = { port = 443, cidr = ["0.0.0.0/0"] }
  }
}
```

### 🏗️ Modules Terraform
```hcl
# Structure modulaire
modules/
├── compute/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── network/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── security/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf

# Utilisation des modules
module "network" {
  source = "./modules/network"
  
  vpc_cidr     = var.vpc_cidr
  project_name = var.project_name
  environment  = var.environment
}

module "compute" {
  source = "./modules/compute"
  
  vpc_id           = module.network.vpc_id
  subnet_ids       = module.network.public_subnet_ids
  security_group_id = module.security.web_sg_id
  
  instance_type = var.instance_type
  key_name      = var.ssh_key_name
}
```

## 🔐 Gestion d'État et Backend

### 💾 Configuration Backend S3
```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "myproject-terraform-state"
    key            = "infrastructure/terraform.tfstate"
    region         = "eu-west-3"
    
    # Sécurité et verrouillage
    encrypt                = true
    kms_key_id            = "arn:aws:kms:eu-west-3:123456789:key/xxxx"
    dynamodb_table        = "terraform-locks"
    
    # Versioning et rollback
    versioning            = true
    workspace_key_prefix  = "workspaces"
  }
}

# Configuration DynamoDB pour les locks
resource "aws_dynamodb_table" "terraform_locks" {
  name           = "terraform-locks"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = {
    Name = "Terraform State Locks"
  }
}
```

### 🔄 Workspaces Terraform
```bash
# Gestion des environnements avec workspaces
terraform workspace list
terraform workspace new production
terraform workspace new staging
terraform workspace select development

# Variables par workspace
# terraform/workspaces/development.tfvars
instance_type = "t2.micro"
environment   = "dev"

# terraform/workspaces/production.tfvars
instance_type = "t3.small"
environment   = "prod"

# Déploiement par environnement
terraform workspace select production
terraform apply -var-file="workspaces/production.tfvars"
```

## 📊 Import et Migration

### 📥 Import de Ressources Existantes
```bash
# Import d'une instance EC2 existante
terraform import aws_instance.web i-1234567890abcdef0

# Import d'un Security Group
terraform import aws_security_group.main sg-12345678

# Import d'une clé SSH
terraform import aws_key_pair.main mykey

# Génération de configuration à partir de ressources importées
terraform show -no-color > imported-config.tf
```

### 🔄 Migration d'État
```bash
# Sauvegarde de l'état actuel
terraform state pull > backup.tfstate

# Déplacement de ressources dans l'état
terraform state mv aws_instance.old aws_instance.new

# Suppression de l'état sans destruction
terraform state rm aws_instance.temporary

# Remplacement forcé d'une ressource
terraform apply -replace=aws_instance.web
```

## 🛠️ Debugging et Dépannage

### 🔍 Debug Terraform
```bash
# Niveaux de logging
export TF_LOG=TRACE  # TRACE, DEBUG, INFO, WARN, ERROR
export TF_LOG_PATH="terraform.log"

# Validation approfondie
terraform validate -json

# Planning avec détails
terraform plan -detailed-exitcode -out=plan.out

# Application avec parallélisme contrôlé
terraform apply -parallelism=1

# Refresh de l'état
terraform refresh
```

### 📊 Analyse de l'État
```bash
# Affichage de l'état complet
terraform show

# Liste des ressources dans l'état
terraform state list

# Détails d'une ressource spécifique
terraform state show aws_instance.web

# Graphique des dépendances
terraform graph | dot -Tpng > graph.png
```

## 🔧 Outils et Extensions

### 🛠️ Outils CLI Utiles
```bash
# Terraform Lint (tflint)
tflint --init
tflint

# Terraform Format
terraform fmt -recursive

# Terraform Docs (pour documenter)
terraform-docs markdown table . > README.md

# Checkov (sécurité)
checkov -f main.tf

# TFSec (sécurité)
tfsec .

# Infracost (estimation des coûts)
infracost breakdown --path .
```

### 🔌 Extensions VS Code
```json
{
  "recommendations": [
    "hashicorp.terraform",
    "ms-vscode.powershell",
    "redhat.vscode-yaml",
    "ms-azuretools.vscode-docker"
  ]
}
```

## 📈 Optimisation et Bonnes Pratiques

### ✅ Best Practices
```hcl
# 1. Utilisation de variables pour tout
variable "common_tags" {
  description = "Tags communs à toutes les ressources"
  type        = map(string)
  default = {
    Environment = "production"
    Project     = "myproject"
    ManagedBy   = "Terraform"
  }
}

# 2. Ressources avec tags cohérents
resource "aws_instance" "web" {
  # ...existing code...
  
  tags = merge(
    var.common_tags,
    {
      Name = "${var.project_name}-web-${var.environment}"
      Type = "web-server"
    }
  )
}

# 3. Validation stricte
variable "environment" {
  description = "Environment name"
  type        = string
  
  validation {
    condition = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

# 4. Outputs structurés
output "application_urls" {
  description = "URLs d'accès aux applications"
  value = {
    for k, v in aws_instance.web_servers : k => {
      ssh = "ssh -i ~/.ssh/key admin@${v.public_ip}"
      web = "http://${v.public_ip}"
    }
  }
}
```

### 🚀 Optimisation Performance
```hcl
# Utilisation de data sources efficaces
data "aws_availability_zones" "available" {
  state = "available"
}

# Provisioners uniquement si nécessaire
resource "aws_instance" "web" {
  # ...existing code...
  
  # Éviter les provisioners quand possible
  # Préférer cloud-init ou AMI custom
  user_data = base64encode(templatefile("scripts/setup.sh", {
    hostname = "${var.project_name}-web"
  }))
}

# Depends_on explicite seulement si nécessaire
resource "aws_instance" "web" {
  # ...existing code...
  
  # Terraform détecte automatiquement les dépendances
  # via les références de ressources
  vpc_security_group_ids = [aws_security_group.web.id]
}
```

---

**📚 Navigation :**
- [🤖 Ansible Guide](Ansible-Guide.md) - Guide Ansible détaillé
- [🔐 Sécurité](Security.md) - Sécurisation avec Terraform
- [📊 API Reference](API-Reference.md) - Référence complète des variables