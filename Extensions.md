# 🔌 Guide des Extensions

Extensions et modules complémentaires pour enrichir votre infrastructure.

## 🌐 Extensions Web

### 📊 Extension Monitoring Web

```php
<?php
// Simple system monitoring API

header('Content-Type: application/json');

function getSystemInfo() {
    return [
        'timestamp' => date('c'),
        'hostname' => gethostname(),
        'uptime' => trim(file_get_contents('/proc/uptime')),
        'load_average' => sys_getloadavg(),
        'memory' => getMemoryInfo(),
        'disk' => getDiskInfo(),
        'services' => getServiceStatus()
    ];
}

function getMemoryInfo() {
    $meminfo = file_get_contents('/proc/meminfo');
    preg_match('/MemTotal:\s+(\d+)/', $meminfo, $total);
    preg_match('/MemAvailable:\s+(\d+)/', $meminfo, $available);

    return [
        'total' => intval($total[1] ?? 0),
        'available' => intval($available[1] ?? 0),
        'usage_percent' => round((1 - ($available[1] ?? 0) / ($total[1] ?? 1)) * 100, 2)
    ];
}

function getDiskInfo() {
    $bytes = disk_total_space('/');
    $free = disk_free_space('/');

    return [
        'total' => $bytes,
        'free' => $free,
        'used' => $bytes - $free,
        'usage_percent' => round(($bytes - $free) / $bytes * 100, 2)
    ];
}

function getServiceStatus() {
    $services = ['apache2', 'ssh', 'fail2ban'];
    $status = [];

    foreach ($services as $service) {
        $output = shell_exec("systemctl is-active $service 2>/dev/null");
        $status[$service] = trim($output) === 'active';
    }

    return $status;
}

echo json_encode(getSystemInfo(), JSON_PRETTY_PRINT);
?>
```

### 📈 Dashboard JavaScript

```javascript
// Real-time monitoring dashboard

class SystemDashboard {
  constructor() {
    this.updateInterval = 5000; // 5 seconds
    this.charts = {};
    this.init();
  }

  async init() {
    await this.createCharts();
    this.startUpdating();
  }

  async fetchSystemData() {
    try {
      const response = await fetch("/status.php");
      return await response.json();
    } catch (error) {
      console.error("Failed to fetch system data:", error);
      return null;
    }
  }

  createCharts() {
    // CPU Chart
    this.charts.cpu = new Chart(document.getElementById("cpu-chart"), {
      type: "line",
      data: {
        labels: [],
        datasets: [
          {
            label: "CPU Usage %",
            data: [],
            borderColor: "rgb(75, 192, 192)",
            tension: 0.1,
          },
        ],
      },
      options: {
        responsive: true,
        scales: {
          y: {
            beginAtZero: true,
            max: 100,
          },
        },
      },
    });

    // Memory Chart
    this.charts.memory = new Chart(document.getElementById("memory-chart"), {
      type: "doughnut",
      data: {
        labels: ["Used", "Free"],
        datasets: [
          {
            data: [0, 100],
            backgroundColor: ["#ff6384", "#36a2eb"],
          },
        ],
      },
    });
  }

  updateCharts(data) {
    if (!data) return;

    const now = new Date().toLocaleTimeString();

    // Update CPU chart
    this.charts.cpu.data.labels.push(now);
    this.charts.cpu.data.datasets[0].data.push(data.load_average[0] * 100);

    // Keep only last 20 points
    if (this.charts.cpu.data.labels.length > 20) {
      this.charts.cpu.data.labels.shift();
      this.charts.cpu.data.datasets[0].data.shift();
    }

    this.charts.cpu.update();

    // Update memory chart
    this.charts.memory.data.datasets[0].data = [
      data.memory.usage_percent,
      100 - data.memory.usage_percent,
    ];
    this.charts.memory.update();

    // Update service status
    this.updateServiceStatus(data.services);
  }

  updateServiceStatus(services) {
    for (const [service, isActive] of Object.entries(services)) {
      const element = document.getElementById(`service-${service}`);
      if (element) {
        element.className = `service-status ${
          isActive ? "active" : "inactive"
        }`;
        element.textContent = `${service}: ${isActive ? "Active" : "Inactive"}`;
      }
    }
  }

  async startUpdating() {
    const updateData = async () => {
      const data = await this.fetchSystemData();
      this.updateCharts(data);
    };

    // Initial update
    await updateData();

    // Regular updates
    setInterval(updateData, this.updateInterval);
  }
}

// Initialize dashboard when page loads
document.addEventListener("DOMContentLoaded", () => {
  new SystemDashboard();
});
```

## 🗄️ Extensions Base de Données

### 🔧 Extension MySQL

```yaml
---
- name: Install MySQL server and client
  package:
    name:
      - mysql-server
      - mysql-client
      - python3-pymysql
    state: present

- name: Start and enable MySQL service
  systemd:
    name: mysql
    state: started
    enabled: yes

- name: Secure MySQL installation
  mysql_user:
    name: root
    password: "{{ mysql_root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
    state: present

- name: Create application databases
  mysql_db:
    name: "{{ item.name }}"
    state: present
    login_user: root
    login_password: "{{ mysql_root_password }}"
  loop: "{{ mysql_databases | default([]) }}"

- name: Create MySQL users
  mysql_user:
    name: "{{ item.username }}"
    password: "{{ item.password }}"
    priv: "{{ item.database }}.*:{{ item.privileges | default('ALL') }}"
    state: present
    login_user: root
    login_password: "{{ mysql_root_password }}"
  loop: "{{ mysql_users | default([]) }}"

- name: Configure MySQL for performance
  template:
    src: mysql-performance.cnf.j2
    dest: /etc/mysql/conf.d/performance.cnf
  notify: restart mysql
```

### 🔧 Configuration MySQL Performance

```ini
# MySQL Performance Configuration

[mysqld]
# InnoDB settings
innodb_buffer_pool_size = {{ (ansible_memtotal_mb * 0.7) | int }}M
innodb_log_file_size = 256M
innodb_log_buffer_size = 64M
innodb_flush_log_at_trx_commit = 2

# Query cache
query_cache_type = 1
query_cache_size = 64M
query_cache_limit = 2M

# Connection settings
max_connections = {{ mysql_max_connections | default('200') }}
thread_cache_size = 16
table_open_cache = 4096

# Binary logging
log_bin = /var/log/mysql/mysql-bin.log
expire_logs_days = 7
max_binlog_size = 100M

# Slow query log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2
```

## 🔐 Extensions Sécurité

### 🛡️ Extension Fail2Ban Avancée

```yaml
---
- name: Install Fail2Ban with extensions
  package:
    name:
      - fail2ban
      - whois
      - geoip-bin
    state: present

- name: Create custom Fail2Ban filters
  template:
    src: "{{ item }}.conf.j2"
    dest: "/etc/fail2ban/filter.d/{{ item }}.conf"
  loop:
    - apache-custom
    - ssh-ddos
    - apache-badbots
  notify: restart fail2ban

- name: Configure advanced Fail2Ban jails
  template:
    src: jail.local.j2
    dest: /etc/fail2ban/jail.local
  notify: restart fail2ban

- name: Create Fail2Ban notification script
  copy:
    content: |
      #!/bin/bash
      # Fail2Ban notification script

      JAIL="$1"
      ACTION="$2"
      IP="$3"

      # Log the action
      logger "Fail2Ban: $ACTION IP $IP in jail $JAIL"

      # Send notification (if configured)
      if [ -n "$NOTIFICATION_EMAIL" ]; then
          echo "Fail2Ban Alert: $ACTION IP $IP in jail $JAIL at $(date)" | \
          mail -s "Fail2Ban Alert from $(hostname)" "$NOTIFICATION_EMAIL"
      fi

      # Custom actions based on jail
      case "$JAIL" in
          "ssh-ddos")
              # More aggressive action for SSH attacks
              iptables -I INPUT -s "$IP" -j DROP
              ;;
          "apache-badbots")
              # Log bot information
              whois "$IP" >> "/var/log/fail2ban/bots.log"
              ;;
      esac
    dest: /etc/fail2ban/action.d/notification.sh
    mode: "0755"
```

### 🔍 Extension Monitoring Sécurité

```bash
#!/bin/bash
# Advanced security monitoring script

LOGFILE="/var/log/security-monitor.log"
ALERT_EMAIL="admin@example.com"

log_alert() {
    echo "$(date): SECURITY ALERT - $1" | tee -a "$LOGFILE"
    if command -v mail &> /dev/null && [ -n "$ALERT_EMAIL" ]; then
        echo "$1" | mail -s "Security Alert from $(hostname)" "$ALERT_EMAIL"
    fi
}

# Check for suspicious login attempts
check_login_attempts() {
    failed_logins=$(grep "Failed password" /var/log/auth.log | grep "$(date +%b\ %d)" | wc -l)
    if [ "$failed_logins" -gt 50 ]; then
        log_alert "High number of failed login attempts: $failed_logins"
    fi
}

# Check for new sudo users
check_sudo_users() {
    current_sudo_users=$(getent group sudo | cut -d: -f4)
    if [ -f "/tmp/last_sudo_users" ]; then
        last_sudo_users=$(cat /tmp/last_sudo_users)
        if [ "$current_sudo_users" != "$last_sudo_users" ]; then
            log_alert "Sudo group membership changed: $current_sudo_users"
        fi
    fi
    echo "$current_sudo_users" > /tmp/last_sudo_users
}

# Check for unusual network connections
check_network_connections() {
    suspicious_connections=$(netstat -tuln | grep -E ":23|:135|:445|:1433|:3389" | wc -l)
    if [ "$suspicious_connections" -gt 0 ]; then
        log_alert "Suspicious network ports detected"
    fi
}

# Check file integrity
check_file_integrity() {
    critical_files=("/etc/passwd" "/etc/shadow" "/etc/sudoers" "/etc/ssh/sshd_config")
    for file in "${critical_files[@]}"; do
        if [ -f "$file" ]; then
            current_hash=$(sha256sum "$file" | cut -d' ' -f1)
            hash_file="/var/lib/security-monitor/$(basename "$file").hash"

            if [ -f "$hash_file" ]; then
                stored_hash=$(cat "$hash_file")
                if [ "$current_hash" != "$stored_hash" ]; then
                    log_alert "Critical file modified: $file"
                fi
            fi

            mkdir -p "$(dirname "$hash_file")"
            echo "$current_hash" > "$hash_file"
        fi
    done
}

# Main execution
check_login_attempts
check_sudo_users
check_network_connections
check_file_integrity
```

## 📊 Extensions Monitoring

### 📈 Extension Prometheus

```yaml
---
- name: Create prometheus user
  user:
    name: prometheus
    system: yes
    shell: /bin/false
    home: /var/lib/prometheus

- name: Download and install Prometheus
  unarchive:
    src: "https://github.com/prometheus/prometheus/releases/download/v{{ prometheus_version }}/prometheus-{{ prometheus_version }}.linux-amd64.tar.gz"
    dest: /tmp
    remote_src: yes
    creates: "/tmp/prometheus-{{ prometheus_version }}.linux-amd64"

- name: Install Prometheus binaries
  copy:
    src: "/tmp/prometheus-{{ prometheus_version }}.linux-amd64/{{ item }}"
    dest: "/usr/local/bin/{{ item }}"
    mode: "0755"
    remote_src: yes
  loop:
    - prometheus
    - promtool

- name: Create Prometheus directories
  file:
    path: "{{ item }}"
    state: directory
    owner: prometheus
    group: prometheus
    mode: "0755"
  loop:
    - /etc/prometheus
    - /var/lib/prometheus

- name: Configure Prometheus
  template:
    src: prometheus.yml.j2
    dest: /etc/prometheus/prometheus.yml
    owner: prometheus
    group: prometheus
  notify: restart prometheus

- name: Create Prometheus systemd service
  template:
    src: prometheus.service.j2
    dest: /etc/systemd/system/prometheus.service
  notify:
    - reload systemd
    - restart prometheus
```

### 📊 Configuration Prometheus

```yaml
# Prometheus configuration

global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "rules/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets:
{% for host in groups['all'] %}
        - '{{ hostvars[host]['ansible_default_ipv4']['address'] }}:9100'
{% endfor %}

  - job_name: 'apache-exporter'
    static_configs:
      - targets:
{% for host in groups['webservers'] %}
        - '{{ hostvars[host]['ansible_default_ipv4']['address'] }}:9117'
{% endfor %}

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - localhost:9093

# Custom recording rules
recording_rules:
  - name: instance_rules
    rules:
      - record: instance:node_cpu_utilisation:rate5m
        expr: 1 - avg without (cpu) (rate(node_cpu_seconds_total{mode="idle"}[5m]))

      - record: instance:node_memory_utilisation:ratio
        expr: 1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes
```

## 🔄 Extensions CI/CD

### 🚀 Extension GitHub Actions

```yaml
name: Deploy with Extensions

on:
  push:
    branches: [main]
    paths:
      - "terraform/**"
      - "ansible/**"
      - "extensions/**"
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        default: "staging"
        type: choice
        options:
          - staging
          - production
      extensions:
        description: "Extensions to deploy"
        required: false
        default: "monitoring,security"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.6.0

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-3

      - name: Terraform Init
        run: cd terraform && terraform init

      - name: Terraform Plan
        run: cd terraform && terraform plan -var-file="environments/${{ github.event.inputs.environment || 'staging' }}.tfvars"

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main'
        run: cd terraform && terraform apply -auto-approve -var-file="environments/${{ github.event.inputs.environment || 'staging' }}.tfvars"

      - name: Deploy Extensions
        run: |
          # Install ansible
          pip install ansible

          # Deploy selected extensions
          IFS=',' read -ra EXTENSIONS <<< "${{ github.event.inputs.extensions || 'monitoring,security' }}"
          for ext in "${EXTENSIONS[@]}"; do
            if [ -f "ansible/playbooks/extension-${ext}.yml" ]; then
              ansible-playbook -i ansible/inventory ansible/playbooks/extension-${ext}.yml
            fi
          done
```

---

**📚 Navigation :**

- [💡 Exemples](Examples.md) - Exemples d'utilisation des extensions
- [📊 API Reference](API-Reference.md) - API des extensions
- [❓ FAQ](FAQ.md) - Questions sur les extensions
