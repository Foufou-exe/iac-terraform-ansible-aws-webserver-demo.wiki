# 🏗️ Architecture du Système

Cette page détaille l'architecture complète de l'infrastructure déployée.

## 🎯 Vue d'Ensemble

### 📊 Architecture Globale
```
┌─────────────────────────────────────────────────────────────┐
│                        INTERNET                             │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                  AWS VPC (Default)                         │
│                                                             │
│  ┌─────────────────┐                ┌─────────────────┐    │
│  │  Security Group │                │  Security Group │    │
│  │                 │                │                 │    │
│  │  ┌───────────┐  │                │  ┌───────────┐  │    │
│  │  │  Ansible  │  │────────SSH─────│  │    Web    │  │    │
│  │  │  Server   │  │                │  │  Server   │  │    │
│  │  │           │  │                │  │           │  │    │
│  │  └───────────┘  │                │  └───────────┘  │    │
│  └─────────────────┘                └─────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔗 Flux de Communication
```
User ──HTTP──▶ Web Server (Apache2)
             
Ansible Server ──SSH──▶ Web Server (Configuration)

User ──SSH──▶ Ansible Server (Administration)
User ──SSH──▶ Web Server (Maintenance)
```

## 🖥️ Composants Infrastructure

### 🤖 Serveur Ansible (Control Node)
```yaml
Rôle: Orchestration et Configuration Management
Spécifications:
  - Instance: t2.micro (1 vCPU, 1GB RAM)
  - OS: Debian 12 (Bookworm)
  - Storage: 15GB EBS GP3 (Encrypted)
  - Ports: 22 (SSH)

Services Installés:
  - Ansible Core
  - Python3
  - SSH Client
  - Git (pré-installé)

Configuration:
  - Playbooks Ansible: ~/ansible/
  - Inventory: ~/ansible/host.ini
  - Clés SSH: ~/.ssh/web-apache-tm-key
```

### 🌐 Serveur Web (Managed Node)
```yaml
Rôle: Hébergement Web et Services
Spécifications:
  - Instance: t2.micro (1 vCPU, 1GB RAM)
  - OS: Debian 12 (Bookworm)
  - Storage: 15GB EBS GP3 (Encrypted)
  - Ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)

Services Installés:
  - Apache2 2.4+
  - UFW Firewall
  - Logrotate

Configuration:
  - DocumentRoot: /var/www/html/
  - Logs: /var/log/apache2/
  - Config: /etc/apache2/
```

## 🔐 Architecture de Sécurité

### 🛡️ Security Groups
```yaml
Main Security Group:
  Inbound Rules:
    - SSH (22): 0.0.0.0/0
    - HTTP (80): 0.0.0.0/0
    - HTTPS (443): 0.0.0.0/0
    - ICMP: 0.0.0.0/0
  
  Outbound Rules:
    - All Traffic: 0.0.0.0/0

Recommandations Production:
  - SSH: Restreindre aux IPs d'administration
  - HTTP/HTTPS: Utiliser un Load Balancer
  - ICMP: Optionnel en production
```

### 🔑 Gestion des Clés SSH
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Utilisateur   │    │  Serveur Ansible │    │  Serveur Web    │
│                 │    │                  │    │                 │
│ Clé Principale  │───▶│ Clé Principale   │    │ Clé Principale  │
│ (id_rsa)        │    │ (id_rsa)         │    │ (id_rsa)        │
│                 │    │                  │    │                 │
│                 │    │ Clé Web Server   │───▶│ Clé Ansible     │
│                 │    │ (web-apache-key) │    │ (ansible-key)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### 🔒 Chiffrement et Protection
- **EBS Volumes**: Chiffrement au repos (AES-256)
- **Transit**: SSH (RSA 2048/4096 bits)
- **Network**: Security Groups + UFW
- **Access**: Authentification par clé uniquement

## 🌐 Architecture Réseau

### 📡 Configuration Réseau AWS
```yaml
VPC: Default VPC (aws-region)
Subnets: Default Public Subnets
Internet Gateway: Default IGW
Route Tables: Default Route Table

Adressage:
  - VPC CIDR: 172.31.0.0/16
  - Subnet: 172.31.x.0/20 (par AZ)
  - Instances: DHCP automatique
```

### 🔄 Flux de Données
```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Client    │────▶│   Internet   │────▶│ AWS Region  │
│             │     │   Gateway    │     │             │
└─────────────┘     └──────────────┘     └─────────────┘
                                                │
                                         ┌──────▼──────┐
                                         │ Default VPC │
                                         │             │
                                         │ ┌─────────┐ │
                                         │ │Instance │ │
                                         │ │         │ │
                                         │ └─────────┘ │
                                         └─────────────┘
```

## 📦 Architecture Logicielle

### 🐧 Stack Système
```
┌─────────────────────────────────────┐
│            Applications             │
├─────────────────────────────────────┤
│         Apache2 / Ansible          │
├─────────────────────────────────────┤
│           Debian 12 OS             │
├─────────────────────────────────────┤
│            AWS EC2 HVM             │
├─────────────────────────────────────┤
│         AWS Infrastructure          │
└─────────────────────────────────────┘
```

### 🔧 Composants Terraform
```yaml
Providers:
  - hashicorp/aws: 5.100.0
  - hashicorp/tls: 4.1.0
  - hashicorp/null: 3.2.4

Resources Created:
  - aws_instance (x2)
  - aws_key_pair (x3)
  - aws_security_group (x1)
  - tls_private_key (x3)
  - data.aws_ami (x1)

Dependencies:
  Web Server → Ansible Server
  Key Pairs → TLS Keys
  Instances → Security Group
```

## 🔄 Architecture de Déploiement

### 📋 Pipeline de Déploiement
```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Terraform  │───▶│     AWS      │───▶│    Ansible   │
│              │    │              │    │              │
│ • Variables  │    │ • Instances  │    │ • Playbooks  │
│ • Resources  │    │ • Network    │    │ • Config     │
│ • State      │    │ • Security   │    │ • Services   │
└──────────────┘    └──────────────┘    └──────────────┘
```

### ⚙️ Provisioning Workflow
```
1. Terraform Init
   ├── Download Providers
   ├── Initialize Backend
   └── Validate Configuration

2. Resource Creation
   ├── Security Group
   ├── TLS Key Generation
   ├── AWS Key Pairs
   └── EC2 Instances

3. Instance Provisioning
   ├── Cloud-init Bootstrap
   ├── Package Installation
   ├── SSH Key Distribution
   └── Service Configuration

4. Ansible Execution
   ├── Inventory Generation
   ├── Playbook Transfer
   ├── Remote Execution
   └── Service Validation
```

## 🏗️ Patterns Architecturaux

### 🎯 Infrastructure as Code (IaC)
```yaml
Principes Appliqués:
  - Declarative Configuration
  - Version Control
  - Idempotency
  - Immutable Infrastructure
  - State Management

Avantages:
  - Reproductibilité
  - Versioning
  - Rollback Capability
  - Documentation as Code
  - Team Collaboration
```

### 🔄 Configuration Management
```yaml
Ansible Approach:
  - Push-based Model
  - Agentless Architecture
  - SSH Communication
  - YAML Playbooks
  - Idempotent Operations

Benefits:
  - Simple Setup
  - Secure Communication
  - Human Readable
  - Extensible
  - Integration Ready
```

## 📊 Architecture de Monitoring

### 🔍 Points de Surveillance
```yaml
Infrastructure Level:
  - Instance Status
  - CPU/Memory Usage
  - Disk Space
  - Network Connectivity

Application Level:
  - Apache Status
  - HTTP Response Codes
  - Response Times
  - Error Logs

Security Level:
  - SSH Login Attempts
  - Security Group Changes
  - Failed Authentication
  - Unusual Network Activity
```

### 📈 Métriques Clés
```yaml
Availability:
  - Instance Uptime: >99.9%
  - Service Availability: >99.9%
  - SSH Connectivity: <5s

Performance:
  - HTTP Response Time: <500ms
  - SSH Connection Time: <3s
  - Ansible Execution: <2min

Security:
  - Failed Login Attempts: <10/hour
  - Security Updates: Daily check
  - Certificate Validity: >30 days
```

## 🚀 Évolution et Scalabilité

### 📈 Options de Scaling
```yaml
Vertical Scaling (Scale Up):
  Current: t2.micro
  Options: t2.small, t2.medium, t3.small
  
Horizontal Scaling (Scale Out):
  - Multiple Web Servers
  - Load Balancer
  - Auto Scaling Groups
  - Multiple AZ Deployment

Architecture Evolution:
  - Application Load Balancer
  - RDS Database
  - ElastiCache
  - CloudFront CDN
  - Route 53 DNS
```

### 🔄 Migration Paths
```yaml
Phase 1 - Current:
  └── Single Region, Single AZ

Phase 2 - High Availability:
  └── Multi-AZ Deployment

Phase 3 - Distributed:
  └── Multi-Region Setup

Phase 4 - Microservices:
  └── Container-based Architecture
```

## 🛠️ Architecture Decisions (ADR)

### ✅ Décisions Techniques

**1. Choice of Debian 12**
- Reasons: Stability, Security updates, Package availability
- Alternatives: Ubuntu, Amazon Linux 2
- Trade-offs: Newer packages vs. stability

**2. t2.micro Instance Type**
- Reasons: Free tier eligibility, Cost optimization
- Alternatives: t3.micro, t2.small
- Trade-offs: Performance vs. cost

**3. Single Region Deployment**
- Reasons: Simplicity, Cost, Learning purpose
- Alternatives: Multi-region setup
- Trade-offs: Availability vs. complexity

**4. Direct SSH Access**
- Reasons: Simplicity, Direct management
- Alternatives: Bastion host, SSM Session Manager
- Trade-offs: Security vs. simplicity

---

**📚 Navigation :**
- [🔧 Terraform Guide](Terraform-Guide.md) - Détails techniques Terraform
- [🤖 Ansible Guide](Ansible-Guide.md) - Détails techniques Ansible
- [🔐 Sécurité](Security.md) - Guide de sécurité approfondi
