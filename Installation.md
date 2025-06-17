# 🔧 Guide d'Installation

Cette page vous guide dans l'installation de tous les outils nécessaires pour ce projet.

## 📋 Prérequis Système

### Système d'Exploitation Supportés

- ✅ **Windows** 10/11 (PowerShell 5.1+)
- ✅ **macOS** 10.15+ (Monterey recommandé)
- ✅ **Linux** Ubuntu 18.04+, Debian 10+, CentOS 7+

### Ressources Requises

- **RAM** : 4GB minimum, 8GB recommandé
- **Stockage** : 10GB d'espace libre
- **Réseau** : Connexion internet stable
- **Permissions** : Droits administrateur pour l'installation

## 🛠️ Installation par Système

### 🪟 Windows

#### Méthode 1 : Chocolatey (Recommandée)

```powershell
# Ouvrir PowerShell en tant qu'Administrateur
# Installer Chocolatey
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Installer les outils
choco install terraform git vscode -y

# Vérifier les installations
terraform version
git --version
```

#### Méthode 2 : Installation Manuelle

1. **Terraform**

   - Télécharger depuis [terraform.io](https://www.terraform.io/downloads.html)
   - Extraire dans `C:\terraform\`
   - Ajouter au PATH : `C:\terraform\`

2. **Git**

   - Télécharger depuis [git-scm.com](https://git-scm.com/download/win)
   - Installer avec les options par défaut

3. **Vérification**
   ```cmd
   terraform version
   git --version
   ```

### 🍎 macOS

#### Méthode 1 : Homebrew (Recommandée)

```bash
# Installer Homebrew si nécessaire
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Installer les outils
brew install terraform git

# Vérifier les installations
terraform version
git --version
```

#### Méthode 2 : Installation Manuelle

```bash
# Télécharger Terraform
curl -fsSL -o terraform.zip https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_darwin_amd64.zip
unzip terraform.zip
sudo mv terraform /usr/local/bin/
rm terraform.zip

# Git est généralement pré-installé, sinon :
# Installer Xcode Command Line Tools
xcode-select --install
```

### 🐧 Linux

#### Ubuntu/Debian

```bash
# Mise à jour du système
sudo apt-get update && sudo apt-get upgrade -y

# Installation des prérequis
sudo apt-get install -y gnupg software-properties-common curl wget unzip

# Ajouter le repository Terraform
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"

# Installer les outils
sudo apt-get update
sudo apt-get install -y terraform git

# Vérifier les installations
terraform version
git --version
```

#### CentOS/RHEL/Fedora

```bash
# CentOS/RHEL
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install terraform git

# Fedora
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf -y install terraform git
```

## 🔐 Configuration SSH

### Génération des Clés SSH

```bash
# Générer une nouvelle paire de clés
ssh-keygen -t rsa -b 4096 -C "votre-email@example.com"

# Accepter l'emplacement par défaut : ~/.ssh/id_rsa
# Définir une passphrase (optionnel mais recommandé)

# Vérifier la génération
ls -la ~/.ssh/
# Fichiers attendus : id_rsa (privée), id_rsa.pub (publique)
```

### Configuration SSH Avancée

```bash
# Créer le fichier de configuration SSH
cat << 'EOF' > ~/.ssh/config
# Configuration générale
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null

# Configuration pour les serveurs AWS
Host aws-*
    User admin
    IdentityFile ~/.ssh/id_rsa
    Port 22
EOF

# Définir les permissions correctes
chmod 600 ~/.ssh/config
```

## ☁️ Configuration AWS CLI (Optionnel)

### Installation AWS CLI

```bash
# Windows (Chocolatey)
choco install awscli -y

# macOS (Homebrew)
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### Configuration AWS CLI

```bash
# Configurer les credentials
aws configure

# Entrer vos informations :
# AWS Access Key ID: VOTRE_ACCESS_KEY
# AWS Secret Access Key: VOTRE_SECRET_KEY
# Default region: eu-west-3
# Default output format: json

# Tester la configuration
aws sts get-caller-identity
```

## 🧪 Vérification de l'Installation

### Script de Vérification

```bash
#!/bin/bash
# check-installation.sh

echo "🔍 Vérification de l'installation..."

# Vérifier Terraform
if command -v terraform &> /dev/null; then
    echo "✅ Terraform: $(terraform version | head -n1)"
else
    echo "❌ Terraform non trouvé"
fi

# Vérifier Git
if command -v git &> /dev/null; then
    echo "✅ Git: $(git --version)"
else
    echo "❌ Git non trouvé"
fi

# Vérifier les clés SSH
if [ -f ~/.ssh/id_rsa ] && [ -f ~/.ssh/id_rsa.pub ]; then
    echo "✅ Clés SSH présentes"
    echo "   Empreinte: $(ssh-keygen -lf ~/.ssh/id_rsa.pub)"
else
    echo "❌ Clés SSH manquantes"
fi

# Vérifier AWS CLI (optionnel)
if command -v aws &> /dev/null; then
    echo "✅ AWS CLI: $(aws --version)"
else
    echo "⚠️  AWS CLI non trouvé (optionnel)"
fi

echo "🎉 Vérification terminée !"
```

### Exécuter le Script

```bash
# Rendre le script exécutable
chmod +x check-installation.sh

# Exécuter
./check-installation.sh
```

## 🔧 Outils Optionnels

### Éditeurs de Code Recommandés

- **Visual Studio Code** avec extensions :
  - HashiCorp Terraform
  - YAML
  - Git Lens
- **JetBrains IntelliJ** avec plugin Terraform
- **Vim/Neovim** avec plugins appropriés

### Installation VS Code Extensions

```bash
# Extensions recommandées pour VS Code
code --install-extension hashicorp.terraform
code --install-extension redhat.ansible
code --install-extension ms-vscode.powershell
code --install-extension eamodio.gitlens
```

## 🐳 Installation avec Docker (Alternative)

Si vous préférez utiliser Docker pour isoler l'environnement :

```dockerfile
# Dockerfile pour l'environnement de développement
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    git \
    openssh-client \
    && rm -rf /var/lib/apt/lists/*

# Installer Terraform
RUN curl -fsSL -o terraform.zip https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip \
    && unzip terraform.zip \
    && mv terraform /usr/local/bin/ \
    && rm terraform.zip

WORKDIR /workspace
```

```bash
# Construire et utiliser l'image
docker build -t terraform-env .
docker run -it -v $(pwd):/workspace terraform-env bash
```

## 🚨 Problèmes Courants

### Terraform command not found

```bash
# Vérifier le PATH
echo $PATH

# Ajouter Terraform au PATH (Linux/macOS)
export PATH=$PATH:/usr/local/bin

# Windows : ajouter via les variables d'environnement système
```

### Permissions SSH

```bash
# Corriger les permissions SSH
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

### Proxy d'Entreprise

```bash
# Configuration proxy pour Terraform
export HTTP_PROXY=http://proxy.company.com:8080
export HTTPS_PROXY=http://proxy.company.com:8080
export TF_CLI_CONFIG_FILE=~/.terraformrc

# Fichier ~/.terraformrc
cat << 'EOF' > ~/.terraformrc
plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"
disable_checkpoint = true
EOF
```

## ✅ Prochaines Étapes

Une fois l'installation terminée :

1. **[Configuration](Configuration.md)** - Configurer AWS et les variables
2. **[Déploiement](Deployment.md)** - Déployer votre première infrastructure
3. **[Architecture](Architecture.md)** - Comprendre l'architecture du projet

---

**💡 Conseil** : Gardez vos outils à jour en vérifiant régulièrement les nouvelles versions.
