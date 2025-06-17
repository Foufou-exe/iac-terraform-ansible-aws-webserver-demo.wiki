# 🚀 Guide de Déploiement

Ce guide vous accompagne dans le déploiement complet de votre infrastructure AWS.

## 📋 Pré-requis de Déploiement

### ✅ Checklist Avant Déploiement
- [ ] Terraform installé et configuré
- [ ] Clés AWS configurées
- [ ] Clés SSH générées
- [ ] Fichier `terraform.tfvars` configuré
- [ ] Connexion internet stable
- [ ] Permissions AWS suffisantes

### 🔍 Validation Pre-Déploiement
```bash
# Script de validation
#!/bin/bash
echo "🔍 Validation pré-déploiement..."

# Vérifier Terraform
terraform version || exit 1

# Vérifier configuration
terraform validate || exit 1

# Vérifier clés SSH
test -f ~/.ssh/id_rsa.pub || exit 1

# Test credentials AWS
terraform plan -target=data.aws_ami.main || exit 1

echo "✅ Validation réussie !"
```

## 🚀 Processus de Déploiement

### Étape 1 : Initialisation
```bash
# Naviguer vers le répertoire
cd terraform

# Initialiser Terraform
terraform init

# Expected output:
# Terraform has been successfully initialized!
```

### Étape 2 : Planification
```bash
# Générer le plan de déploiement
terraform plan

# Sauvegarder le plan (optionnel)
terraform plan -out=deployment.tfplan
```

#### 📊 Ressources qui seront créées
- **2 instances EC2** (Ansible + Web Server)
- **3 paires de clés SSH** (Main + Ansible + Web)
- **1 Security Group** avec règles réseau
- **2 volumes EBS** chiffrés
- **Diverses ressources réseau**

### Étape 3 : Déploiement
```bash
# Déploiement complet
terraform apply

# Ou avec plan pré-généré
terraform apply deployment.tfplan

# Confirmer avec 'yes' quand demandé
```

### ⏱️ Timeline de Déploiement
```
[0:00] 🔧 Création Security Group
[0:30] 🔑 Génération clés TLS
[1:00] 🖥️ Lancement instances EC2
[2:00] ⚙️ Configuration cloud-init
[3:00] 📦 Installation packages
[4:00] 🤖 Exécution Ansible
[5:00] ✅ Déploiement terminé
```

## 📊 Monitoring du Déploiement

### 🔍 Suivi en Temps Réel
```bash
# Terminal 1 : Déploiement
terraform apply

# Terminal 2 : Monitoring AWS
watch -n 30 'aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]" --output table'

# Terminal 3 : Logs système (après création)
ssh -i ~/.ssh/id_rsa admin@ANSIBLE_IP 'tail -f /var/log/cloud-init-output.log'
```

### 📈 Dashboard de Monitoring
```bash
#!/bin/bash
# monitoring-dashboard.sh
while true; do
  clear
  echo "🚀 DÉPLOIEMENT EN COURS - $(date)"
  echo "=================================="
  
  # État Terraform
  if terraform show >/dev/null 2>&1; then
    echo "📋 Terraform: ACTIF"
    terraform output 2>/dev/null | head -5
  else
    echo "📋 Terraform: EN COURS..."
  fi
  
  # État AWS
  INSTANCES=$(aws ec2 describe-instances --query 'Reservations[*].Instances[*].State.Name' --output text 2>/dev/null)
  echo "🖥️ Instances: $INSTANCES"
  
  sleep 10
done
```

## 🔧 Déploiement par Étapes

### 🎯 Déploiement Incrémental
```bash
# 1. Créer uniquement l'infrastructure réseau
terraform apply -target=aws_security_group.main

# 2. Créer les clés SSH
terraform apply -target=aws_key_pair.main

# 3. Déployer le serveur Ansible
terraform apply -target=aws_instance.ansible-tm

# 4. Déployer le serveur Web
terraform apply -target=aws_instance.web-apache-tm

# 5. Finaliser la configuration
terraform apply
```

### 🔄 Déploiement avec Retry
```bash
#!/bin/bash
# deploy-with-retry.sh

MAX_ATTEMPTS=3
ATTEMPT=1

while [ $ATTEMPT -le $MAX_ATTEMPTS ]; do
  echo "🔄 Tentative de déploiement $ATTEMPT/$MAX_ATTEMPTS"
  
  if terraform apply -auto-approve; then
    echo "✅ Déploiement réussi !"
    break
  else
    echo "❌ Échec tentative $ATTEMPT"
    ATTEMPT=$((ATTEMPT + 1))
    
    if [ $ATTEMPT -le $MAX_ATTEMPTS ]; then
      echo "⏱️ Attente avant nouvelle tentative..."
      sleep 60
    fi
  fi
done

if [ $ATTEMPT -gt $MAX_ATTEMPTS ]; then
  echo "💥 Échec après $MAX_ATTEMPTS tentatives"
  exit 1
fi
```

## 🎯 Stratégies de Déploiement

### 🔵 Blue-Green Deployment
```bash
# Configuration pour Blue-Green
# terraform/environments/blue/terraform.tfvars
name_machine_prefix = "blue-myproject"

# terraform/environments/green/terraform.tfvars
name_machine_prefix = "green-myproject"

# Déploiement Green
cd environments/green
terraform apply

# Test et validation
# ...

# Switch du trafic
# Mise à jour DNS/Load Balancer

# Destruction Blue
cd ../blue
terraform destroy
```

### 🌊 Rolling Deployment
```bash
# Déploiement progressif
# 1. Nouveau serveur web
terraform apply -target=aws_instance.web-apache-tm-v2

# 2. Test du nouveau serveur
curl http://NEW_IP

# 3. Switch du trafic
# 4. Suppression ancien serveur
terraform destroy -target=aws_instance.web-apache-tm-v1
```

## 🧪 Tests Post-Déploiement

### ✅ Tests Automatisés
```bash
#!/bin/bash
# post-deployment-tests.sh

echo "🧪 TESTS POST-DÉPLOIEMENT"
echo "========================="

# Récupérer les IPs
ANSIBLE_IP=$(terraform output -raw ansible-tm_public_ip)
WEB_IP=$(terraform output -raw web-apache-tm_public_ip)

# Test 1: Connectivité SSH
echo "🔐 Test SSH Ansible..."
timeout 30 ssh -o ConnectTimeout=10 -i ~/.ssh/id_rsa admin@$ANSIBLE_IP "echo 'SSH OK'" && echo "✅ PASS" || echo "❌ FAIL"

echo "🔐 Test SSH Web..."
timeout 30 ssh -o ConnectTimeout=10 -i ~/.ssh/id_rsa admin@$WEB_IP "echo 'SSH OK'" && echo "✅ PASS" || echo "❌ FAIL"

# Test 2: Service Web
echo "🌐 Test HTTP..."
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://$WEB_IP --connect-timeout 30)
if [ "$HTTP_CODE" = "200" ]; then
  echo "✅ PASS (HTTP $HTTP_CODE)"
else
  echo "❌ FAIL (HTTP $HTTP_CODE)"
fi

# Test 3: Contenu personnalisé
echo "📄 Test contenu personnalisé..."
if curl -s http://$WEB_IP | grep -q "Bienvenue"; then
  echo "✅ PASS"
else
  echo "❌ FAIL"
fi

# Test 4: Ansible fonctionnel
echo "🤖 Test Ansible..."
ssh -i ~/.ssh/id_rsa admin@$ANSIBLE_IP "cd ~/ansible && ansible --version" && echo "✅ PASS" || echo "❌ FAIL"

echo "🎉 Tests terminés !"
```

### 📊 Tests de Performance
```bash
# Test de charge basique
echo "⚡ Test de performance..."

# Test avec curl
time curl http://$WEB_IP

# Test avec ab (Apache Bench)
ab -n 100 -c 10 http://$WEB_IP/

# Test avec wrk
wrk -t4 -c10 -d10s http://$WEB_IP/
```

## 🔄 Rollback et Recovery

### ⏪ Procédure de Rollback
```bash
# 1. Sauvegarde état actuel
cp terraform.tfstate terraform.tfstate.backup.$(date +%Y%m%d_%H%M%S)

# 2. Restauration depuis backup
cp terraform.tfstate.backup.TIMESTAMP terraform.tfstate

# 3. Refresh state
terraform refresh

# 4. Plan de restauration
terraform plan

# 5. Application du rollback
terraform apply
```

### 🆘 Recovery d'Urgence
```bash
#!/bin/bash
# emergency-recovery.sh

echo "🆘 PROCÉDURE DE RECOVERY D'URGENCE"
echo "=================================="

# 1. Tentative de refresh
echo "🔄 Tentative refresh..."
terraform refresh

# 2. Si échec, import manuel des ressources
echo "📥 Import des ressources..."
terraform import aws_instance.ansible-tm INSTANCE_ID_ANSIBLE
terraform import aws_instance.web-apache-tm INSTANCE_ID_WEB

# 3. Reconstruction du state
terraform plan
terraform apply

echo "✅ Recovery terminé"
```

## 📱 Déploiement Mobile/Remote

### 🌐 Déploiement via GitHub Actions
```yaml
# .github/workflows/deploy.yml
name: Deploy Infrastructure

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Terraform
      uses: hashicorp/setup-terraform@v2
      
    - name: Terraform Init
      run: cd terraform && terraform init
      
    - name: Terraform Plan
      run: cd terraform && terraform plan
      env:
        TF_VAR_aws_access_key_id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        TF_VAR_aws_secret_access_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        
    - name: Terraform Apply
      run: cd terraform && terraform apply -auto-approve
      env:
        TF_VAR_aws_access_key_id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        TF_VAR_aws_secret_access_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### 📲 Déploiement via App Mobile
```bash
# Script pour notifications mobile
#!/bin/bash
# notify-mobile.sh

WEBHOOK_URL="YOUR_SLACK_WEBHOOK"

curl -X POST -H 'Content-type: application/json' \
--data "{\"text\":\"🚀 Déploiement terminé!\nAnsible: $ANSIBLE_IP\nWeb: http://$WEB_IP\"}" \
$WEBHOOK_URL
```

## 📋 Checklist Post-Déploiement

### ✅ Validation Complète
- [ ] Instances créées et running
- [ ] SSH accessible sur les deux serveurs
- [ ] Site web accessible en HTTP
- [ ] Ansible fonctionnel
- [ ] Logs sans erreurs
- [ ] Security Groups correctement configurés
- [ ] Clés SSH déployées
- [ ] Page personnalisée affichée
- [ ] Tests automatisés passés
- [ ] Documentation mise à jour
- [ ] Équipe notifiée

### 🔧 Actions de Suivi
- [ ] Configurer monitoring
- [ ] Planifier maintenance
- [ ] Documenter configuration
- [ ] Former les utilisateurs
- [ ] Planifier backup

---

**🎉 Félicitations !** Votre infrastructure est déployée et opérationnelle !

**📚 Prochaines étapes :**
- [🔄 Maintenance](Maintenance.md) - Maintenir votre infrastructure
- [⚡ Performance](Performance.md) - Optimiser les performances
- [🎯 Customization](Customization.md) - Personnaliser votre déploiement
