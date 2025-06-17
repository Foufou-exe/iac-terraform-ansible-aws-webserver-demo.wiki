# ⚡ Guide de Performance

Guide complet pour optimiser les performances de votre infrastructure AWS.

## 🎯 Métriques de Performance

### 📊 Indicateurs Clés (KPIs)
```yaml
Infrastructure:
  - Response Time: < 200ms
  - Uptime: > 99.9%
  - CPU Usage: < 70%
  - Memory Usage: < 80%
  - Disk I/O: < 80%

Application:
  - Apache Response: < 500ms
  - SSH Connection: < 3s
  - Page Load: < 2s
  - Error Rate: < 1%
```

### 🔍 Outils de Mesure
```bash
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\scripts\performance-test.sh
#!/bin/bash
# Performance testing script

echo "⚡ PERFORMANCE ANALYSIS"
echo "======================"

# CPU Performance
echo "🖥️ CPU Analysis:"
lscpu | grep -E "CPU|Model|Core|Thread"
iostat -c 1 3 | tail -1

# Memory Performance  
echo -e "\n💾 Memory Analysis:"
free -h
vmstat 1 3 | tail -1

# Disk Performance
echo -e "\n💿 Disk Performance:"
iostat -x 1 3 | grep -A1 "Device"

# Network Performance
echo -e "\n🌐 Network Analysis:"
sar -n DEV 1 3 | grep -E "eth0|ens"

# Apache Performance
echo -e "\n🌍 Web Server Performance:"
apache2ctl status 2>/dev/null || echo "Apache not configured for status"
curl -o /dev/null -s -w "Connect: %{time_connect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" http://localhost/
```

## 🚀 Optimisation Infrastructure

### ⚡ Instance EC2 Optimisée
```hcl
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\terraform\performance-optimized.tf
# High-performance instance configuration
resource "aws_instance" "optimized_web" {
  ami           = data.aws_ami.main.id
  instance_type = "t3.medium"  # Better performance than t2.micro
  
  # Enhanced networking
  ena_support    = true
  sriov_net_support = "simple"
  
  # Optimized storage
  root_block_device {
    volume_type = "gp3"
    volume_size = 30
    iops        = 3000
    throughput  = 125
    encrypted   = true
  }
  
  # Performance monitoring
  monitoring = true
  
  # Placement group for low latency
  placement_group = aws_placement_group.cluster.id
  
  # User data for performance tuning
  user_data = base64encode(templatefile("${path.module}/scripts/performance-init.sh", {
    // ...existing code...
  }))
}

# Placement group for optimal performance
resource "aws_placement_group" "cluster" {
  name     = "performance-cluster"
  strategy = "cluster"
}
```

### 🔧 Script d'Optimisation Système
```bash
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\scripts\performance-init.sh
#!/bin/bash
# System performance optimization script

# Kernel parameters for performance
cat > /etc/sysctl.d/99-performance.conf << EOF
# Network performance
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 65536 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_congestion_control = bbr

# File system performance
vm.swappiness = 10
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# CPU performance
kernel.sched_migration_cost_ns = 5000000
kernel.sched_autogroup_enabled = 0
EOF

# Apply kernel parameters
sysctl --system

# CPU governor for performance
echo performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Disable unnecessary services
systemctl disable bluetooth.service
systemctl disable cups.service
systemctl disable ModemManager.service
```

## 🌐 Optimisation Apache

### ⚡ Configuration Apache Performance
```yaml
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\ansible\roles\apache-performance\tasks\main.yml
---
- name: Install Apache performance modules
  apache2_module:
    name: "{{ item }}"
    state: present
  loop:
    - expires
    - headers
    - deflate
    - http2
    - cache
    - cache_disk
  notify: restart apache

- name: Configure Apache for performance
  template:
    src: performance.conf.j2
    dest: /etc/apache2/conf-available/performance.conf
  notify: restart apache

- name: Enable performance configuration
  command: a2enconf performance
  notify: restart apache

- name: Optimize Apache MPM
  template:
    src: mpm_prefork.conf.j2
    dest: /etc/apache2/mods-available/mpm_prefork.conf
  notify: restart apache
```

### 🔧 Template Apache Performance
```apache
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\ansible\roles\apache-performance\templates\performance.conf.j2
# Apache Performance Configuration

# Compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Caching
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg "access plus 1 month"
    ExpiresByType image/jpeg "access plus 1 month"
    ExpiresByType image/gif "access plus 1 month"
    ExpiresByType image/png "access plus 1 month"
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/pdf "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
    ExpiresByType application/x-javascript "access plus 1 month"
    ExpiresByType text/javascript "access plus 1 month"
</IfModule>

# HTTP/2 Support
<IfModule mod_http2.c>
    Protocols h2 h2c http/1.1
    H2Direct on
    H2Push on
</IfModule>

# Keep-Alive optimization
KeepAlive On
KeepAliveTimeout 5
MaxKeepAliveRequests 100

# Server optimization
ServerLimit {{ ansible_processor_vcpus * 2 }}
ThreadLimit 25
ThreadsPerChild 25
MaxRequestWorkers {{ ansible_processor_vcpus * 50 }}
```

## 📊 Monitoring Performance

### 🔍 Monitoring Avancé avec Ansible
```yaml
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\ansible\playbooks\performance-monitoring.yml
---
- name: Setup performance monitoring
  hosts: all
  become: yes
  
  tasks:
    - name: Install performance monitoring tools
      package:
        name:
          - sysstat
          - iotop
          - htop
          - nload
          - vnstat
          - apache2-utils
        state: present
    
    - name: Configure sysstat for continuous monitoring
      lineinfile:
        path: /etc/default/sysstat
        regexp: '^ENABLED'
        line: 'ENABLED="true"'
    
    - name: Create performance monitoring script
      template:
        src: performance-monitor.sh.j2
        dest: /usr/local/bin/performance-monitor.sh
        mode: '0755'
    
    - name: Setup performance monitoring cron
      cron:
        name: "Performance monitoring"
        minute: "*/1"
        job: "/usr/local/bin/performance-monitor.sh"
```

### 📈 Dashboard Performance
```bash
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\scripts\performance-dashboard.sh
#!/bin/bash
# Real-time performance dashboard

while true; do
    clear
    echo "⚡ PERFORMANCE DASHBOARD - $(date)"
    echo "=================================="
    
    # CPU Usage
    cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    echo "🖥️ CPU: ${cpu_usage}%"
    
    # Memory Usage
    memory_info=$(free | grep Mem)
    memory_used=$(echo $memory_info | awk '{printf "%.1f", $3/$2 * 100.0}')
    echo "💾 Memory: ${memory_used}%"
    
    # Disk Usage
    disk_usage=$(df / | tail -1 | awk '{print $5}')
    echo "💿 Disk: $disk_usage"
    
    # Network Traffic
    rx_bytes=$(cat /sys/class/net/eth0/statistics/rx_bytes 2>/dev/null || echo 0)
    tx_bytes=$(cat /sys/class/net/eth0/statistics/tx_bytes 2>/dev/null || echo 0)
    echo "🌐 Network: RX $(numfmt --to=iec $rx_bytes) / TX $(numfmt --to=iec $tx_bytes)"
    
    # Apache Status
    if command -v apache2ctl &> /dev/null; then
        apache_procs=$(pgrep apache2 | wc -l)
        echo "🌍 Apache: $apache_procs processes"
    fi
    
    # Load Average
    load_avg=$(cat /proc/loadavg | awk '{print $1, $2, $3}')
    echo "📊 Load: $load_avg"
    
    echo -e "\nPress Ctrl+C to exit"
    sleep 5
done
```

## 🔧 Optimisation Réseau

### 🌐 Configuration Réseau Optimisée
```yaml
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\ansible\roles\network-optimization\tasks\main.yml
---
- name: Optimize network settings
  sysctl:
    name: "{{ item.name }}"
    value: "{{ item.value }}"
    sysctl_set: yes
    sysctl_file: /etc/sysctl.d/99-network-performance.conf
  loop:
    - { name: "net.core.rmem_max", value: "16777216" }
    - { name: "net.core.wmem_max", value: "16777216" }
    - { name: "net.ipv4.tcp_rmem", value: "4096 65536 16777216" }
    - { name: "net.ipv4.tcp_wmem", value: "4096 65536 16777216" }
    - { name: "net.ipv4.tcp_congestion_control", value: "bbr" }
    - { name: "net.ipv4.tcp_slow_start_after_idle", value: "0" }
    - { name: "net.ipv4.tcp_tw_reuse", value: "1" }

- name: Install and configure irqbalance
  package:
    name: irqbalance
    state: present

- name: Start irqbalance service
  service:
    name: irqbalance
    state: started
    enabled: yes
```

## 🔋 Optimisation Stockage

### 💿 Configuration Disque Performance
```yaml
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\ansible\roles\storage-optimization\tasks\main.yml
---
- name: Install storage optimization tools
  package:
    name:
      - hdparm
      - smartmontools
    state: present

- name: Optimize filesystem mount options
  mount:
    path: /
    src: "{{ ansible_mounts | selectattr('mount', 'equalto', '/') | map(attribute='device') | first }}"
    fstype: ext4
    opts: defaults,noatime,nodiratime
    state: mounted

- name: Configure I/O scheduler
  lineinfile:
    path: /etc/default/grub
    regexp: '^GRUB_CMDLINE_LINUX_DEFAULT='
    line: 'GRUB_CMDLINE_LINUX_DEFAULT="quiet splash elevator=deadline"'
  notify: update grub

- name: Set up log rotation for performance
  copy:
    content: |
      /var/log/apache2/*.log {
          daily
          missingok
          rotate 14
          compress
          notifempty
          create 644 www-data adm
          sharedscripts
          postrotate
              systemctl reload apache2
          endscript
      }
    dest: /etc/logrotate.d/apache2-performance
```

## 📊 Tests de Charge

### 🧪 Script de Test de Charge
```bash
# filepath: c:\Users\thiba\Documents\Environnement_dev\aws-deploy\scripts\load-test.sh
#!/bin/bash
# Load testing script using various tools

TARGET_URL="http://localhost"
CONCURRENT_USERS=10
DURATION=60
REQUESTS=1000

echo "🧪 LOAD TESTING SUITE"
echo "===================="
echo "Target: $TARGET_URL"
echo "Duration: ${DURATION}s"
echo "Concurrent Users: $CONCURRENT_USERS"

# Test with Apache Bench
if command -v ab &> /dev/null; then
    echo -e "\n📊 Apache Bench Test:"
    ab -n $REQUESTS -c $CONCURRENT_USERS $TARGET_URL/
fi

# Test with curl (basic)
echo -e "\n🔄 Curl Response Time Test:"
for i in {1..10}; do
    curl -o /dev/null -s -w "Response %d: %{time_total}s\n" $i $TARGET_URL/
done

# Test with wrk (if available)
if command -v wrk &> /dev/null; then
    echo -e "\n⚡ Wrk Load Test:"
    wrk -t4 -c$CONCURRENT_USERS -d${DURATION}s $TARGET_URL/
fi

# System load during test
echo -e "\n📈 System Load During Test:"
echo "CPU: $(top -bn1 | grep "Cpu(s)" | awk '{print $2}')"
echo "Memory: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
echo "Load: $(cat /proc/loadavg | awk '{print $1, $2, $3}')"
```

### 🎯 Recommandations par Charge

```yaml
# Traffic Level Recommendations
Light Traffic (< 1000 req/day):
  instance_type: t2.micro
  disk_iops: 100
  monitoring: basic

Medium Traffic (1K-10K req/day):
  instance_type: t3.small
  disk_iops: 1000
  monitoring: detailed
  load_balancer: false

High Traffic (10K-100K req/day):
  instance_type: t3.medium
  disk_iops: 3000
  monitoring: advanced
  load_balancer: true
  auto_scaling: true

Enterprise (> 100K req/day):
  instance_type: t3.large+
  disk_iops: 10000+
  monitoring: real-time
  load_balancer: true
  auto_scaling: true
  cdn: true
```

---

**📚 Navigation :**
- [🔄 Maintenance](Maintenance.md) - Maintenance pour performance
- [🎯 Customization](Customization.md) - Personnalisation performance
- [📊 API Reference](API-Reference.md) - Variables de performance