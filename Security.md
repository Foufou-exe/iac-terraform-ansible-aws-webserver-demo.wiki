# 🔐 Guide de Sécurité

Guide complet pour sécuriser votre infrastructure AWS et vos configurations.

## 🎯 Vue d'Ensemble Sécurité

### 🛡️ Modèle de Sécurité en Couches
```
┌─────────────────────────────────────────┐
│           Sécurité Réseau               │ ← Security Groups, NACLs
├─────────────────────────────────────────┤
│           Sécurité Instance             │ ← UFW, SSH, Users
├─────────────────────────────────────────┤
│           Sécurité Application          │ ← Apache, SSL, Headers
├─────────────────────────────────────────┤
│           Sécurité Données              │ ← Encryption, Backup
└─────────────────────────────────────────┘
```

### 🔍 Matrice de Risques
| Composant | Risque | Impact | Mitigation |
|-----------|--------|--------|------------|
| SSH Access | Élevé | Critique | Key-only, Fail2ban, IP restriction |
| Web Server | Moyen | Élevé | HTTPS, Security headers, Updates |
| Données | Élevé | Critique | Encryption, Backup, Access control |

## 🔐 Sécurité Infrastructure AWS

### 🛡️ Security Groups Renforcés
```hcl
# filepath: terraform/security-enhanced.tf
resource "aws_security_group" "web_restricted" {
  name_prefix = "web-restricted-"
  description = "Restricted security group for web servers"
  
  # SSH restreint aux IPs d'administration
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = var.admin_cidrs  # Liste des IPs autorisées
  }
  
  # HTTP/HTTPS via Load Balancer uniquement
  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }
  
  # Monitoring depuis Bastion
  ingress {
    from_port       = 9090
    to_port         = 9090
    protocol        = "tcp"
    security_groups = [aws_security_group.monitoring.id]
  }
  
  # Egress restreint
  egress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # HTTP pour packages
  }
  
  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # HTTPS pour packages
  }
  
  tags = {
    Name = "restricted-web-sg"
  }
}
```

### 🔑 Gestion des Clés SSH Avancée
```hcl
# Rotation automatique des clés
resource "tls_private_key" "rotation_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
  
  # Rotation basée sur le temps
  keepers = {
    date = formatdate("YYYY-MM", timestamp())
  }
}

# Clé de secours
resource "tls_private_key" "emergency_key" {
  algorithm = "ED25519"  # Plus sécurisé et rapide
}

# Sauvegarde sécurisée des clés
resource "aws_ssm_parameter" "private_key_backup" {
  name  = "/secure/ssh-keys/emergency-key"
  type  = "SecureString"
  value = tls_private_key.emergency_key.private_key_pem
  
  tags = {
    Environment = "production"
    Purpose     = "emergency-access"
  }
}
```

### 🔒 Chiffrement Complet
```hcl
# KMS Key pour chiffrement
resource "aws_kms_key" "main" {
  description             = "Main encryption key for project"
  deletion_window_in_days = 7
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "Enable IAM policies"
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"
        }
        Action   = "kms:*"
        Resource = "*"
      }
    ]
  })
}

# Alias pour faciliter l'utilisation
resource "aws_kms_alias" "main" {
  name          = "alias/project-main-key"
  target_key_id = aws_kms_key.main.key_id
}

# EBS volumes chiffrés
resource "aws_instance" "secure_web" {
  # ...existing code...
  
  root_block_device {
    volume_type = "gp3"
    volume_size = var.disk_size
    encrypted   = true
    kms_key_id  = aws_kms_key.main.arn
  }
}
```

## 🛡️ Sécurité Système Linux

### 🔐 Configuration SSH Durcie
```yaml
# filepath: ansible/roles/security/tasks/ssh.yml
---
- name: Configure secure SSH
  blockinfile:
    path: /etc/ssh/sshd_config
    block: |
      # Protocol and encryption
      Protocol 2
      Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
      MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com
      KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group16-sha512
      
      # Authentication
      PermitRootLogin no
      PasswordAuthentication no
      PubkeyAuthentication yes
      AuthenticationMethods publickey
      
      # Connection limits
      MaxAuthTries 3
      MaxSessions 2
      MaxStartups 2
      LoginGraceTime 60
      
      # Disable unused features
      AllowAgentForwarding no
      AllowTcpForwarding no
      X11Forwarding no
      PermitTunnel no
      
      # Logging
      LogLevel INFO
      SyslogFacility AUTH
    backup: yes
  notify: restart ssh
  tags: [ssh, security]

- name: Create SSH banner
  copy:
    content: |
      *******************************************
      * WARNING: Authorized Access Only!       *
      * All activity is monitored and logged   *
      *******************************************
    dest: /etc/ssh/banner
    mode: '0644'

- name: Enable SSH banner
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?Banner'
    line: 'Banner /etc/ssh/banner'
  notify: restart ssh
```

### 🔥 Configuration Firewall UFW
```yaml
# filepath: ansible/roles/security/tasks/firewall.yml
---
- name: Install UFW
  package:
    name: ufw
    state: present

- name: Reset UFW to defaults
  ufw:
    state: reset

- name: Set UFW default policies
  ufw:
    direction: "{{ item.direction }}"
    policy: "{{ item.policy }}"
  loop:
    - { direction: 'incoming', policy: 'deny' }
    - { direction: 'outgoing', policy: 'allow' }

- name: Allow SSH from specific IPs
  ufw:
    rule: allow
    port: '22'
    proto: tcp
    src: "{{ item }}"
  loop: "{{ allowed_ssh_ips }}"

- name: Allow HTTP and HTTPS
  ufw:
    rule: allow
    port: "{{ item }}"
    proto: tcp
  loop:
    - '80'
    - '443'

- name: Enable UFW logging
  ufw:
    logging: 'on'

- name: Enable UFW
  ufw:
    state: enabled
```

### 🛡️ Fail2Ban Configuration
```yaml
# filepath: ansible/roles/security/tasks/fail2ban.yml
---
- name: Install Fail2Ban
  package:
    name: fail2ban
    state: present

- name: Configure Fail2Ban local settings
  copy:
    content: |
      [DEFAULT]
      bantime = 3600
      findtime = 600
      maxretry = 3
      backend = systemd
      
      [sshd]
      enabled = true
      port = ssh
      logpath = %(sshd_log)s
      maxretry = 3
      bantime = 3600
      
      [apache-auth]
      enabled = true
      port = http,https
      logpath = /var/log/apache2/error.log
      maxretry = 5
      
      [apache-badbots]
      enabled = true
      port = http,https
      logpath = /var/log/apache2/access.log
      maxretry = 2
    dest: /etc/fail2ban/jail.local
    backup: yes
  notify: restart fail2ban

- name: Start and enable Fail2Ban
  systemd:
    name: fail2ban
    state: started
    enabled: yes
```

## 🌐 Sécurité Web (Apache)

### 🔒 Configuration SSL/TLS
```yaml
# filepath: ansible/roles/apache/tasks/ssl.yml
---
- name: Install SSL module
  apache2_module:
    name: ssl
    state: present
  notify: restart apache

- name: Generate strong DH parameters
  command: openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
  args:
    creates: /etc/ssl/certs/dhparam.pem

- name: Configure SSL security
  blockinfile:
    path: /etc/apache2/conf-available/ssl-security.conf
    create: yes
    block: |
      # SSL Security Configuration
      SSLEngine on
      SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
      SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
      SSLHonorCipherOrder on
      SSLCompression off
      SSLSessionTickets off
      SSLUseStapling on
      SSLStaplingResponderTimeout 5
      SSLStaplingReturnResponderErrors off
      SSLStaplingCache shmcb:/var/run/ocsp(128000)
      
      # Security Headers
      Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
      Header always set X-Frame-Options DENY
      Header always set X-Content-Type-Options nosniff
      Header always set Referrer-Policy "strict-origin-when-cross-origin"
      Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
  notify: restart apache

- name: Enable SSL security configuration
  command: a2enconf ssl-security
  notify: restart apache
```

### 🛡️ Headers de Sécurité
```apache
# filepath: ansible/templates/security-headers.conf.j2
# Security Headers Configuration
<IfModule mod_headers.c>
    # HSTS (HTTP Strict Transport Security)
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    
    # XSS Protection
    Header always set X-XSS-Protection "1; mode=block"
    
    # Prevent MIME type sniffing
    Header always set X-Content-Type-Options "nosniff"
    
    # Clickjacking protection
    Header always set X-Frame-Options "SAMEORIGIN"
    
    # Referrer Policy
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    
    # Content Security Policy
    Header always set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self'; frame-ancestors 'none';"
    
    # Remove server information
    Header always unset Server
    Header always unset X-Powered-By
    
    # Feature Policy
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=(), usb=(), magnetometer=(), gyroscope=()"
</IfModule>

# Hide Apache version
ServerTokens Prod
ServerSignature Off
```

## 🔍 Monitoring et Logging Sécurisé

### 📊 Configuration Logwatch
```yaml
# filepath: ansible/roles/monitoring/tasks/logwatch.yml
---
- name: Install logwatch
  package:
    name: logwatch
    state: present

- name: Configure logwatch
  copy:
    content: |
      LogDir = /var/log
      MailTo = admin@example.com
      MailFrom = logwatch@{{ ansible_hostname }}
      Detail = Med
      Service = All
      Range = yesterday
      Format = html
      
      # Custom services
      Service = "-zz-network"
      Service = "-zz-sys"
      Service = "sshd"
      Service = "apache"
      Service = "fail2ban"
    dest: /etc/logwatch/conf/logwatch.conf
    backup: yes

- name: Setup daily logwatch cron
  cron:
    name: "Daily logwatch report"
    hour: "6"
    minute: "0"
    job: "/usr/sbin/logwatch --output mail"
```

### 🔐 Audit avec Auditd
```yaml
# filepath: ansible/roles/security/tasks/audit.yml
---
- name: Install auditd
  package:
    name: auditd
    state: present

- name: Configure audit rules
  blockinfile:
    path: /etc/audit/rules.d/audit.rules
    create: yes
    block: |
      # Delete all existing rules
      -D
      
      # Buffer size
      -b 8192
      
      # Failure mode (0=silent, 1=printk, 2=panic)
      -f 1
      
      # Monitor sudo usage
      -w /usr/bin/sudo -p x -k sudo_usage
      
      # Monitor SSH
      -w /etc/ssh/sshd_config -p wa -k ssh_config
      -w /var/log/auth.log -p wa -k auth_log
      
      # Monitor Apache
      -w /etc/apache2/ -p wa -k apache_config
      -w /var/www/ -p wa -k web_content
      
      # Monitor system files
      -w /etc/passwd -p wa -k passwd_changes
      -w /etc/group -p wa -k group_changes
      -w /etc/shadow -p wa -k shadow_changes
      
      # Monitor file permissions
      -a always,exit -F arch=b64 -S chmod -S fchmod -S fchmodat -F auid>=1000 -F auid!=4294967295 -k perm_mod
      
      # Lock configuration
      -e 2
  notify: restart auditd
```

## 🔄 Sauvegarde et Recovery Sécurisé

### 💾 Script de Sauvegarde Chiffré
```bash
# filepath: ansible/files/secure-backup.sh
#!/bin/bash
# Secure backup script with encryption

BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
GPG_RECIPIENT="backup@example.com"
S3_BUCKET="secure-backups-bucket"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Backup system configuration
tar -czf "$BACKUP_DIR/system-config-$DATE.tar.gz" \
    /etc/apache2/ \
    /etc/ssh/ \
    /etc/ufw/ \
    /var/www/html/ \
    2>/dev/null

# Backup logs
tar -czf "$BACKUP_DIR/logs-$DATE.tar.gz" \
    /var/log/apache2/ \
    /var/log/auth.log \
    /var/log/fail2ban.log \
    2>/dev/null

# Encrypt backups
for file in "$BACKUP_DIR"/*.tar.gz; do
    gpg --encrypt --recipient "$GPG_RECIPIENT" --output "${file}.gpg" "$file"
    rm "$file"  # Remove unencrypted version
done

# Upload to S3 (if configured)
if command -v aws &> /dev/null; then
    aws s3 sync "$BACKUP_DIR" "s3://$S3_BUCKET/$(hostname)/"
fi

# Cleanup old backups (keep 30 days)
find "$BACKUP_DIR" -name "*.gpg" -mtime +30 -delete

echo "Backup completed: $(date)"
```

## 🚨 Incident Response

### 🔍 Script de Diagnostic Sécuritaire
```bash
# filepath: ansible/files/security-check.sh
#!/bin/bash
# Security diagnostic script

echo "=== SECURITY DIAGNOSTIC REPORT ==="
echo "Date: $(date)"
echo "Host: $(hostname)"
echo "=================================="

echo -e "\n🔍 SYSTEM STATUS"
echo "Uptime: $(uptime)"
echo "Load: $(cat /proc/loadavg)"
echo "Memory: $(free -h | grep Mem)"

echo -e "\n🔐 SSH STATUS"
echo "SSH Service: $(systemctl is-active ssh)"
echo "SSH Config Check:"
sshd -t && echo "✅ SSH config valid" || echo "❌ SSH config invalid"

echo -e "\n🔥 FIREWALL STATUS"
echo "UFW Status: $(ufw status | head -1)"
echo "Active rules:"
ufw status numbered | grep -v "Status:"

echo -e "\n🛡️ FAIL2BAN STATUS"
echo "Fail2Ban Service: $(systemctl is-active fail2ban)"
echo "Current bans:"
fail2ban-client status | grep "Jail list:" | cut -d: -f2 | tr ',' '\n' | while read jail; do
    if [ -n "$jail" ]; then
        banned=$(fail2ban-client status $jail | grep "Banned IP list" | cut -d: -f2)
        echo "  $jail: $banned"
    fi
done

echo -e "\n🌐 WEB SERVER STATUS"
echo "Apache Service: $(systemctl is-active apache2)"
echo "Apache Config Check:"
apache2ctl configtest && echo "✅ Apache config valid" || echo "❌ Apache config invalid"

echo -e "\n📊 RECENT SECURITY EVENTS"
echo "Failed SSH attempts (last 24h):"
grep "Failed password" /var/log/auth.log | grep "$(date +%b\ %d)" | wc -l

echo "Fail2Ban actions (last 24h):"
grep "$(date +%Y-%m-%d)" /var/log/fail2ban.log | grep "Ban " | wc -l

echo -e "\n🔍 SUSPICIOUS ACTIVITY"
echo "Large files in /tmp:"
find /tmp -size +100M -ls 2>/dev/null | head -5

echo "Unusual network connections:"
netstat -tuln | grep -v "127.0.0.1\|::1" | grep LISTEN

echo "=== END REPORT ==="
```

### 🚨 Plan de Réponse aux Incidents
```yaml
# filepath: ansible/playbooks/incident-response.yml
---
- name: Incident Response Playbook
  hosts: all
  become: yes
  vars:
    incident_mode: false
  
  tasks:
    - block:
        - name: Lock down SSH access
          lineinfile:
            path: /etc/ssh/sshd_config
            regexp: '^AllowUsers'
            line: 'AllowUsers emergency-user'
          notify: restart ssh
        
        - name: Enable aggressive fail2ban
          replace:
            path: /etc/fail2ban/jail.local
            regexp: 'maxretry = 3'
            replace: 'maxretry = 1'
          notify: restart fail2ban
        
        - name: Block all non-essential traffic
          ufw:
            rule: deny
            from_ip: "{{ item }}"
          loop: "{{ suspicious_ips | default([]) }}"
        
        - name: Create incident log
          copy:
            content: |
              INCIDENT RESPONSE ACTIVATED
              Date: {{ ansible_date_time.iso8601 }}
              Host: {{ ansible_hostname }}
              Operator: {{ ansible_user }}
            dest: /var/log/incident-{{ ansible_date_time.epoch }}.log
      
      when: incident_mode | bool
      tags: [incident, emergency]
```

---

**📚 Navigation :**
- [🔄 Maintenance](Maintenance.md) - Maintenance sécurisée
- [⚡ Performance](Performance.md) - Performance et sécurité
- [📊 API Reference](API-Reference.md) - Variables de sécurité