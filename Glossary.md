# 📖 Glossaire

Définitions des termes techniques utilisés dans ce projet.

## 🔤 A

**AMI (Amazon Machine Image)**
Image de machine virtuelle préconfigurée utilisée pour lancer des instances EC2. Contient le système d'exploitation et les logiciels de base.

**Ansible**
Outil d'automatisation et de gestion de configuration agentless. Utilise SSH pour configurer les serveurs distants via des playbooks YAML.

**Auto Scaling**
Service AWS qui ajuste automatiquement le nombre d'instances EC2 en fonction de la demande et des métriques définies.

**Availability Zone (AZ)**
Zone géographique isolée au sein d'une région AWS, conçue pour être indépendante des pannes dans d'autres zones.

## 🔤 B

**Backend (Terraform)**
Configuration qui détermine où Terraform stocke son fichier d'état. Peut être local ou distant (S3, Consul, etc.).

**Blue-Green Deployment**
Stratégie de déploiement utilisant deux environnements identiques (blue et green) pour minimiser les interruptions de service.

## 🔤 C

**CIDR (Classless Inter-Domain Routing)**
Notation pour définir des plages d'adresses IP. Exemple : `10.0.0.0/16` définit 65536 adresses IP.

**Cloud-init**
Service de cloud computing pour l'initialisation automatique des instances lors du premier démarrage.

**Control Node**
Serveur central dans Ansible depuis lequel les playbooks sont exécutés sur les managed nodes.

## 🔤 D

**Data Source (Terraform)**
Permet de récupérer des informations sur des ressources existantes (AMI, VPC, etc.) sans les gérer.

**Drift (Configuration)**
Différence entre l'état désiré (défini dans le code) et l'état réel de l'infrastructure.

## 🔤 E

**EBS (Elastic Block Store)**
Service de stockage persistant haute performance pour les instances EC2.

**EC2 (Elastic Compute Cloud)**
Service de machines virtuelles d'Amazon Web Services.

**Egress**
Trafic réseau sortant d'une ressource (opposé à ingress).

## 🔤 F

**Fail2Ban**
Logiciel de sécurité qui analyse les logs et bannit les IP suspectes en modifiant les règles iptables.

**Free Tier**
Niveau gratuit d'AWS permettant d'utiliser certains services gratuitement pendant 12 mois.

## 🔤 G

**GP3 (General Purpose SSD v3)**
Type de volume EBS optimisé pour les performances et le coût.

## 🔤 H

**HCL (HashiCorp Configuration Language)**
Langage déclaratif utilisé par Terraform pour définir l'infrastructure.

**Handler (Ansible)**
Tâche spéciale exécutée seulement quand notifiée par une autre tâche (ex: redémarrer un service).

## 🔤 I

**IaC (Infrastructure as Code)**
Pratique de gestion de l'infrastructure via du code plutôt que des processus manuels.

**Idempotent**
Propriété d'une opération qui produit le même résultat qu'elle soit exécutée une ou plusieurs fois.

**IGW (Internet Gateway)**
Passerelle permettant la communication entre un VPC et Internet.

**Ingress**
Trafic réseau entrant vers une ressource (opposé à egress).

## 🔤 J

**JSON (JavaScript Object Notation)**
Format d'échange de données léger et lisible, utilisé pour les APIs et configurations.

## 🔤 K

**Key Pair**
Paire de clés cryptographiques (publique/privée) utilisée pour l'authentification SSH sur AWS.

## 🔤 L

**Load Balancer**
Service qui distribue le trafic entrant entre plusieurs instances pour améliorer disponibilité et performance.

## 🔤 M

**Managed Node**
Serveur cible configuré par Ansible depuis le control node.

**Module (Terraform)**
Ensemble réutilisable de ressources Terraform organisées dans un dossier.

## 🔤 N

**NACL (Network Access Control List)**
Règles de sécurité réseau au niveau du sous-réseau dans AWS.

## 🔤 O

**Output (Terraform)**
Valeurs exportées par une configuration Terraform, utilisables par d'autres configurations ou affichées à l'utilisateur.

## 🔤 P

**Playbook (Ansible)**
Fichier YAML définissant une série de tâches à exécuter sur des serveurs distants.

**Provider (Terraform)**
Plugin permettant à Terraform d'interagir avec des APIs (AWS, Azure, etc.).

**Provisioner (Terraform)**
Mécanisme pour exécuter des actions sur une ressource après sa création (scripts, commandes).

## 🔤 Q

**Quota**
Limite imposée par AWS sur l'utilisation des ressources (nombre d'instances, etc.).

## 🔤 R

**Region**
Zone géographique AWS contenant plusieurs Availability Zones.

**Resource (Terraform)**
Composant d'infrastructure géré par Terraform (instance, groupe de sécurité, etc.).

**Role (Ansible)**
Ensemble organisé de tâches, variables, fichiers et templates réutilisables.

## 🔤 S

**Security Group**
Firewall virtuel AWS contrôlant le trafic entrant et sortant des instances.

**State (Terraform)**
Fichier contenant l'état actuel de l'infrastructure gérée par Terraform.

**SSH (Secure Shell)**
Protocole de communication sécurisé pour la connexion distante aux serveurs.

## 🔤 T

**Tag**
Métadonnée attribuée aux ressources AWS pour l'organisation et la facturation.

**Template (Ansible)**
Fichier modèle utilisant Jinja2 pour générer dynamiquement des fichiers de configuration.

**TLS (Transport Layer Security)**
Protocole cryptographique pour sécuriser les communications réseau.

## 🔤 U

**UFW (Uncomplicated Firewall)**
Interface simplifiée pour configurer iptables sur Ubuntu/Debian.

**User Data**
Script exécuté automatiquement lors du lancement d'une instance EC2.

## 🔤 V

**Variable (Terraform)**
Paramètre d'entrée permettant de personnaliser une configuration Terraform.

**VPC (Virtual Private Cloud)**
Réseau virtuel isolé dans AWS où vous pouvez lancer des ressources.

**Virtual Host**
Configuration Apache permettant d'héberger plusieurs sites web sur un même serveur.

## 🔤 W

**Workspace (Terraform)**
Environnement isolé permettant de gérer plusieurs états d'infrastructure avec la même configuration.

## 🔤 Y

**YAML (YAML Ain't Markup Language)**
Format de sérialisation de données lisible utilisé par Ansible et d'autres outils.

## 🔤 Z

**Zone (Availability)**
Voir Availability Zone.

---

## 📊 Exemples d'Usage

### 🔧 Terraform
```hcl
# Resource - Ressource gérée
resource "aws_instance" "web" {
  ami           = data.aws_ami.debian.id  # Data source
  instance_type = var.instance_type       # Variable
  
  tags = {
    Name = "WebServer"                     # Tag
  }
}

# Output - Sortie
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

### 🎭 Ansible
```yaml
# Playbook avec rôle et handler
---
- name: Configure web server
  hosts: webservers
  become: yes
  
  roles:                    # Rôle
    - apache
  
  tasks:
    - name: Copy config      # Tâche
      template:              # Template
        src: apache.conf.j2
        dest: /etc/apache2/apache2.conf
      notify: restart apache # Handler
  
  handlers:
    - name: restart apache   # Handler
      service:
        name: apache2
        state: restarted
```

---

**📚 Navigation :**
- [🏠 Accueil](Home) - Retour à l'accueil
- [❓ FAQ](FAQ.md) - Questions fréquentes
- [📊 API Reference](API-Reference.md) - Référence technique
