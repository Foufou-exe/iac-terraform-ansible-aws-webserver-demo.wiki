# ⚙️ Guide de Configuration

Cette page détaille toute la configuration nécessaire avant le déploiement.

## 🎯 Vue d'Ensemble

La configuration se divise en trois parties principales :

1. **Configuration AWS** - Clés d'accès et permissions
2. **Configuration Terraform** - Variables et état
3. **Configuration SSH** - Clés et accès sécurisé

## ☁️ Configuration AWS

### 1. Création d'un Utilisateur IAM

#### Via la Console AWS

```bash
# 1. Connectez-vous à https://console.aws.amazon.com/
# 2. Allez dans IAM > Utilisateurs > Créer un utilisateur
# 3. Nom d'utilisateur : terraform-user
# 4. Type d'accès : Accès par programmation
# 5. Permissions : Attacher des stratégies existantes
```

#### Permissions Minimales Requises

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:*", "iam:GetRole", "iam:PassRole"],
      "Resource": "*"
    }
  ]
}
```

#### Permissions Recommandées (Plus Large)

- **EC2FullAccess** - Gestion complète des instances
- **VPCFullAccess** - Gestion du réseau
- **IAMReadOnlyAccess** - Lecture des rôles IAM

### 2. Récupération des Clés d'Accès

```bash
# Après création de l'utilisateur :
# 1. Cliquez sur l'utilisateur créé
# 2. Onglet "Informations d'identification de sécurité"
# 3. "Créer une clé d'accès"
# 4. Sélectionnez "Interface de ligne de commande (CLI)"
# 5. Notez : Access Key ID et Secret Access Key
```

⚠️ **Important** : Sauvegardez ces clés de manière sécurisée, elles ne seront plus affichées.

### 3. Régions AWS Disponibles

| Région       | Code           | Localisation | Latence EU |
| ------------ | -------------- | ------------ | ---------- |
| EU West 3    | `eu-west-3`    | Paris 🇫🇷     | ⭐⭐⭐     |
| EU West 1    | `eu-west-1`    | Irlande 🇮🇪   | ⭐⭐       |
| EU Central 1 | `eu-central-1` | Francfort 🇩🇪 | ⭐⭐       |
| US East 1    | `us-east-1`    | Virginie 🇺🇸  | ⭐         |

## 🔧 Configuration Terraform

### 1. Fichier terraform.tfvars

```bash
# Copier le template
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

### 2. Configuration Complète

```hcl
# =============================================================================
# CREDENTIALS AWS (OBLIGATOIRE)
# =============================================================================
aws_access_key_id     = "AKIAIOSFODNN7EXAMPLE"
aws_secret_access_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

# =============================================================================
# CONFIGURATION RÉGIONALE
# =============================================================================
aws_region = "eu-west-3"  # Paris (recommandé pour l'Europe)

# =============================================================================
# CONFIGURATION SSH
# =============================================================================
ssh_name_public_key = "id_rsa.pub"     # Nom de votre clé publique
ssh_key_name        = "terraform-key"   # Nom dans AWS
ssh_user            = "admin"           # Utilisateur par défaut Debian

# =============================================================================
# CONFIGURATION DES INSTANCES
# =============================================================================
instance_type = "t2.micro"    # Type d'instance (Free Tier)
disk_size     = 15            # Taille du disque en GB (8-30 gratuit)

# =============================================================================
# PERSONNALISATION
# =============================================================================
name_machine_prefix           = "mon-projet"        # Préfixe des machines
aws_security_group_prefix_name = "mon-projet-sg"    # Préfixe Security Group
aws_security_name             = "mon-projet-security" # Nom Security Group
```

### 3. Variables d'Environnement (Alternative Sécurisée)

Au lieu de mettre les clés dans `terraform.tfvars`, utilisez des variables d'environnement :

```bash
# Linux/macOS
export TF_VAR_aws_access_key_id="VOTRE_ACCESS_KEY"
export TF_VAR_aws_secret_access_key="VOTRE_SECRET_KEY"
export TF_VAR_aws_region="eu-west-3"

# Windows PowerShell
$env:TF_VAR_aws_access_key_id="VOTRE_ACCESS_KEY"
$env:TF_VAR_aws_secret_access_key="VOTRE_SECRET_KEY"
$env:TF_VAR_aws_region="eu-west-3"

# Fichier .env (source avec source .env)
TF_VAR_aws_access_key_id=VOTRE_ACCESS_KEY
TF_VAR_aws_secret_access_key=VOTRE_SECRET_KEY
TF_VAR_aws_region=eu-west-3
```

### 4. Configuration Backend (Optionnel - État Distant)

Pour un travail en équipe, configurez un backend S3 :

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket = "mon-projet-terraform-state"
    key    = "infrastructure/terraform.tfstate"
    region = "eu-west-3"

    # Optionnel : chiffrement et verrouillage
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

## 🔐 Configuration SSH Avancée

### 1. Génération de Clés Spécifiques au Projet

```bash
# Créer une clé dédiée au projet
ssh-keygen -t rsa -b 4096 -f ~/.ssh/aws-terraform-key -C "aws-terraform-project"

# Mettre à jour terraform.tfvars
ssh_name_public_key = "aws-terraform-key.pub"
ssh_key_name        = "aws-terraform-key"
```

### 2. Configuration SSH Client

```bash
# ~/.ssh/config
Host aws-ansible
    HostName %h
    User admin
    IdentityFile ~/.ssh/aws-terraform-key
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null

Host aws-web
    HostName %h
    User admin
    IdentityFile ~/.ssh/aws-terraform-key
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

### 3. Agent SSH (Optionnel)

```bash
# Démarrer l'agent SSH
eval "$(ssh-agent -s)"

# Ajouter la clé
ssh-add ~/.ssh/aws-terraform-key

# Vérifier les clés chargées
ssh-add -l
```

## 🛡️ Configuration de Sécurité

### 1. Restriction d'Accès par IP

Modifier le Security Group pour limiter l'accès SSH :

```hcl
# Dans main.tf, modifier l'ingress SSH
ingress {
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["VOTRE_IP_PUBLIQUE/32"]  # Au lieu de 0.0.0.0/0
}
```

```bash
# Trouver votre IP publique
curl ifconfig.me
# ou
curl ipinfo.io/ip
```

### 2. Configuration du Pare-feu Local

```bash
# Linux (UFW)
sudo ufw allow from VOTRE_IP_PUBLIQUE to any port 22
sudo ufw enable

# macOS (PF)
# Pas nécessaire pour le client

# Windows (Windows Defender)
# Configuration via l'interface graphique
```

### 3. Rotation des Clés

```bash
# Script de rotation des clés SSH
#!/bin/bash
# rotate-keys.sh

DATE=$(date +%Y%m%d)
BACKUP_DIR=~/.ssh/backup

# Créer un backup
mkdir -p $BACKUP_DIR
cp ~/.ssh/aws-terraform-key* $BACKUP_DIR/

# Générer nouvelles clés
ssh-keygen -t rsa -b 4096 -f ~/.ssh/aws-terraform-key-$DATE -C "aws-terraform-$DATE"

# Mettre à jour la configuration
ln -sf ~/.ssh/aws-terraform-key-$DATE ~/.ssh/aws-terraform-key
ln -sf ~/.ssh/aws-terraform-key-$DATE.pub ~/.ssh/aws-terraform-key.pub

echo "Clés rotées avec succès. Ancien backup dans $BACKUP_DIR"
```

## 📋 Validation de la Configuration

### 1. Script de Validation

```bash
#!/bin/bash
# validate-config.sh

echo "🔍 Validation de la configuration..."

# Vérifier les fichiers requis
if [ ! -f "terraform.tfvars" ]; then
    echo "❌ terraform.tfvars manquant"
    exit 1
fi

# Vérifier les clés SSH
SSH_KEY_NAME=$(grep ssh_name_public_key terraform.tfvars | cut -d'"' -f2)
if [ ! -f ~/.ssh/$SSH_KEY_NAME ]; then
    echo "❌ Clé SSH publique manquante: ~/.ssh/$SSH_KEY_NAME"
    exit 1
fi

# Vérifier les credentials AWS
if ! grep -q "AKIA" terraform.tfvars; then
    echo "⚠️  AWS Access Key semble manquante"
fi

# Test Terraform
terraform fmt -check
terraform validate

echo "✅ Configuration validée !"
```

### 2. Test de Connectivité AWS

```bash
# Test avec AWS CLI (si installé)
aws sts get-caller-identity --region eu-west-3

# Test avec Terraform
terraform plan -target=data.aws_ami.main
```

## 🔄 Gestion des Environnements

### 1. Configuration Multi-Environnements

```bash
# Structure recommandée
terraform/
├── environments/
│   ├── dev/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   └── prod/
│       ├── terraform.tfvars
│       └── backend.tf
└── modules/
```

### 2. Exemples de Configuration par Environnement

#### Développement

```hcl
# environments/dev/terraform.tfvars
aws_region      = "eu-west-3"
instance_type   = "t2.micro"
disk_size       = 10
name_machine_prefix = "dev-myproject"
```

#### Production

```hcl
# environments/prod/terraform.tfvars
aws_region      = "eu-west-3"
instance_type   = "t3.small"
disk_size       = 20
name_machine_prefix = "prod-myproject"
```

### 3. Déploiement par Environnement

```bash
# Déploiement dev
cd environments/dev
terraform init
terraform apply

# Déploiement prod
cd ../prod
terraform init
terraform apply
```

## 🚨 Dépannage Configuration

### Erreurs Communes

#### "Access Denied"

```bash
# Vérifier les permissions IAM
aws iam get-user
aws iam list-attached-user-policies --user-name terraform-user
```

#### "Invalid region"

```bash
# Lister les régions disponibles
aws ec2 describe-regions --output table
```

#### "Key pair not found"

```bash
# Vérifier les clés SSH
ls -la ~/.ssh/
# Régénérer si nécessaire
ssh-keygen -t rsa -b 4096 -f ~/.ssh/aws-terraform-key
```

## ✅ Prochaines Étapes

Configuration terminée ? Passez au déploiement :

1. **[Déploiement](Deployment.md)** - Déployer votre infrastructure
2. **[Architecture](Architecture.md)** - Comprendre l'architecture
3. **[Terraform Guide](Terraform-Guide.md)** - Guide approfondi Terraform

---

**💡 Conseil** : Sauvegardez votre configuration dans un gestionnaire de mots de passe sécurisé.
