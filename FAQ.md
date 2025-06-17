# ❓ Questions Fréquemment Posées

Réponses aux questions les plus courantes sur le projet.

## 🚀 Déploiement et Installation

### ❓ Quels sont les prérequis minimum ?
**R:** Les prérequis sont :
- Terraform 1.0+
- Git
- Clés SSH générées
- Compte AWS avec credentials
- 4GB RAM libre pour Terraform
- Connexion internet stable

### ❓ Combien coûte le déploiement sur AWS ?
**R:** Avec la configuration par défaut (t2.micro) :
- **Gratuit** si vous êtes dans le Free Tier AWS
- **~5-10€/mois** après épuisement du Free Tier
- Coûts principaux : instances EC2, stockage EBS, transfert de données

### ❓ Puis-je déployer dans une autre région ?
**R:** Oui, modifiez la variable `aws_region` dans `terraform.tfvars` :
```hcl
aws_region = "us-east-1"  # Virginie
aws_region = "eu-west-1"  # Irlande
aws_region = "ap-southeast-1"  # Singapour
```

### ❓ Comment changer le type d'instance ?
**R:** Modifiez la variable `instance_type` :
```hcl
instance_type = "t3.small"   # Plus de performance
instance_type = "t2.nano"    # Moins cher
```

## 🔐 Sécurité et Accès

### ❓ Comment sécuriser l'accès SSH ?
**R:** Plusieurs options :
1. **Restreindre par IP** dans le Security Group
2. **Changer le port SSH** par défaut
3. **Utiliser des clés SSH avec passphrase**
4. **Activer Fail2Ban** (inclus par défaut)

```hcl
# Dans main.tf, modifier le Security Group
ingress {
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["VOTRE_IP/32"]  # Au lieu de 0.0.0.0/0
}
```

### ❓ Mes clés AWS sont-elles sécurisées ?
**R:** Utilisez les variables d'environnement plutôt que le fichier :
```bash
export TF_VAR_aws_access_key_id="VOTRE_CLE"
export TF_VAR_aws_secret_access_key="VOTRE_SECRET"
```

### ❓ Comment activer HTTPS/SSL ?
**R:** Le projet supporte SSL avec quelques ajouts :
1. Obtenir un certificat (Let's Encrypt recommandé)
2. Configurer Apache pour SSL
3. Rediriger HTTP vers HTTPS

## 🛠️ Configuration et Personnalisation

### ❓ Comment ajouter des sites web supplémentaires ?
**R:** Modifiez le playbook Ansible pour créer plusieurs virtual hosts :
```yaml
websites:
  - name: "site1"
    domain: "site1.example.com"
    document_root: "/var/www/site1"
  - name: "site2"
    domain: "site2.example.com"  
    document_root: "/var/www/site2"
```

### ❓ Puis-je utiliser une autre distribution Linux ?
**R:** Oui, modifiez le data source AMI :
```hcl
# Pour Ubuntu
filter {
  name   = "name"
  values = ["ubuntu/images/hvm-ssd/ubuntu-22.04-amd64-server-*"]
}
owners = ["099720109477"] # Canonical
```

### ❓ Comment installer PHP/MySQL ?
**R:** Ajoutez des tâches dans le playbook Ansible :
```yaml
- name: Install PHP
  package:
    name:
      - php8.1
      - php8.1-mysql
      - php8.1-curl
    state: present
```

## 🔧 Problèmes Techniques

### ❓ "terraform apply" échoue, que faire ?
**R:** Étapes de diagnostic :
1. Vérifiez vos credentials AWS
2. Vérifiez les quotas de votre compte
3. Consultez les logs détaillés :
```bash
export TF_LOG=DEBUG
terraform apply
```

### ❓ Je ne peux pas me connecter en SSH
**R:** Vérifications :
1. Instance complètement démarrée (attendez 2-3 minutes)
2. Security Group permet le port 22
3. Clé SSH correcte et permissions 600
4. Utilisateur correct (admin pour Debian)

### ❓ Le site web ne s'affiche pas
**R:** Étapes de diagnostic :
```bash
# Vérifier Apache
ssh admin@IP_WEB "sudo systemctl status apache2"

# Vérifier les logs
ssh admin@IP_WEB "sudo tail -f /var/log/apache2/error.log"

# Tester localement
ssh admin@IP_WEB "curl localhost"
```

### ❓ Comment voir les logs Ansible ?
**R:** Plusieurs méthodes :
```bash
# Connexion au serveur Ansible
ssh admin@IP_ANSIBLE

# Voir les logs d'installation
sudo tail -f /var/log/cloud-init-output.log

# Relancer Ansible en mode verbose
cd ~/ansible
ansible-playbook -i host.ini playbook.yml -vvv
```

## 📊 Monitoring et Maintenance

### ❓ Comment surveiller les performances ?
**R:** Options disponibles :
1. **Script de monitoring inclus** (dans /usr/local/bin/)
2. **Extension Prometheus** (voir [Extensions](Extensions.md))
3. **CloudWatch AWS** (activation via variable)
4. **Monitoring manuel** via SSH

### ❓ Comment sauvegarder mes données ?
**R:** Script de backup inclus :
```bash
# Sur le serveur
/usr/local/bin/backup-system.sh

# Automatique via cron (déjà configuré)
crontab -l | grep backup
```

### ❓ Comment mettre à jour le système ?
**R:** Playbook Ansible dédié :
```bash
cd ansible
ansible-playbook -i host.ini playbooks/updates.yml
```

## 🔄 Gestion d'Environnements

### ❓ Comment gérer dev/staging/prod ?
**R:** Utilisez les workspaces Terraform :
```bash
# Créer environnements
terraform workspace new development
terraform workspace new production

# Switcher
terraform workspace select production

# Fichiers de variables séparés
terraform apply -var-file="envs/production.tfvars"
```

### ❓ Comment faire du blue-green deployment ?
**R:** Stratégie recommandée :
1. Déployer nouvelle infrastructure (green)
2. Tester la nouvelle version
3. Basculer le trafic (DNS/Load Balancer)
4. Supprimer l'ancienne (blue)

### ❓ Puis-je utiliser ce projet en équipe ?
**R:** Oui, configurez un backend distant :
```hcl
terraform {
  backend "s3" {
    bucket = "team-terraform-state"
    key    = "infrastructure/terraform.tfstate"
    region = "eu-west-3"
  }
}
```

## 🔌 Extensions et Intégrations

### ❓ Comment intégrer avec mon CI/CD ?
**R:** Exemples fournis pour :
- GitHub Actions
- GitLab CI
- Jenkins
- Azure DevOps

Voir [Examples](Examples.md) pour les configurations complètes.

### ❓ Puis-je ajouter un load balancer ?
**R:** Oui, ajoutez une ressource ALB :
```hcl
resource "aws_lb" "main" {
  name               = "main-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = data.aws_subnets.public.ids
}
```

### ❓ Comment intégrer une base de données ?
**R:** Plusieurs options :
1. **RDS AWS** (recommandé pour production)
2. **Base locale** sur l'instance web
3. **Instance dédiée** pour la base

## 🚨 Résolution de Problèmes

### ❓ "Instance limit exceeded"
**R:** Vous avez atteint la limite d'instances :
1. Vérifiez vos instances existantes
2. Terminez les instances inutiles
3. Demandez une augmentation de quota AWS

### ❓ "Access Denied" sur les ressources AWS
**R:** Problème de permissions IAM :
1. Vérifiez vos policies IAM
2. Assurez-vous d'avoir EC2FullAccess
3. Vérifiez la région dans vos credentials

### ❓ Comment nettoyer complètement ?
**R:** Destruction complète :
```bash
# Terraform
terraform destroy -auto-approve

# Nettoyage manuel si nécessaire
aws ec2 describe-instances --filters "Name=tag:ManagedBy,Values=Terraform"
```

## 📚 Ressources Supplémentaires

### ❓ Où trouver plus d'exemples ?
**R:** Consultez :
- [Examples](Examples.md) - Cas d'usage détaillés
- [Extensions](Extensions.md) - Modules supplémentaires
- [Customization](Customization.md) - Personnalisations

### ❓ Comment contribuer au projet ?
**R:** 
1. Fork le repository
2. Créez une branche feature
3. Testez vos changements
4. Ouvrez une Pull Request

### ❓ Où obtenir de l'aide ?
**R:** Plusieurs canaux :
- 🐛 [Issues GitHub][(https://github.com/your-repo](https://github.com/Foufou-exe/iac-terraform-ansible-aws-webserver-demo)/issues)
- 💬 [Discussions](https://github.com/Foufou-exe/iac-terraform-ansible-aws-webserver-demo/discussions)  
- 📧 Email: thibaut.maurras34@gmail.com
- 📖 Documentation complète dans ce wiki

---

**💡 Conseil :** Si votre question n'est pas ici, consultez le [Glossaire](Glossary.md) pour les définitions techniques ou ouvrez une issue GitHub.
