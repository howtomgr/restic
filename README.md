# restic Installation Guide

restic is a free and open-source backup program. Restic provides fast, secure, efficient backup program

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 512MB minimum
  - Storage: 100GB for repos
  - Network: Various backends
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port N/A (default restic port)
  - REST server 8000
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install restic
sudo dnf install -y restic

# Enable and start service
sudo systemctl enable --now restic

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Verify installation
restic version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install restic
sudo apt install -y restic

# Enable and start service
sudo systemctl enable --now restic

# Configure firewall
sudo ufw allow N/A

# Verify installation
restic version
```

### Arch Linux

```bash
# Install restic
sudo pacman -S restic

# Enable and start service
sudo systemctl enable --now restic

# Verify installation
restic version
```

### Alpine Linux

```bash
# Install restic
apk add --no-cache restic

# Enable and start service
rc-update add restic default
rc-service restic start

# Verify installation
restic version
```

### openSUSE/SLES

```bash
# Install restic
sudo zypper install -y restic

# Enable and start service
sudo systemctl enable --now restic

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Verify installation
restic version
```

### macOS

```bash
# Using Homebrew
brew install restic

# Start service
brew services start restic

# Verify installation
restic version
```

### FreeBSD

```bash
# Using pkg
pkg install restic

# Enable in rc.conf
echo 'restic_enable="YES"' >> /etc/rc.conf

# Start service
service restic start

# Verify installation
restic version
```

### Windows

```bash
# Using Chocolatey
choco install restic

# Or using Scoop
scoop install restic

# Verify installation
restic version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/restic

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
restic version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable restic

# Start service
sudo systemctl start restic

# Stop service
sudo systemctl stop restic

# Restart service
sudo systemctl restart restic

# Check status
sudo systemctl status restic

# View logs
sudo journalctl -u restic -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add restic default

# Start service
rc-service restic start

# Stop service
rc-service restic stop

# Restart service
rc-service restic restart

# Check status
rc-service restic status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'restic_enable="YES"' >> /etc/rc.conf

# Start service
service restic start

# Stop service
service restic stop

# Restart service
service restic restart

# Check status
service restic status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start restic
brew services stop restic
brew services restart restic

# Check status
brew services list | grep restic
```

### Windows Service Manager

```powershell
# Start service
net start restic

# Stop service
net stop restic

# Using PowerShell
Start-Service restic
Stop-Service restic
Restart-Service restic

# Check status
Get-Service restic
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream restic_backend {
    server 127.0.0.1:N/A;
}

server {
    listen 80;
    server_name restic.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name restic.example.com;

    ssl_certificate /etc/ssl/certs/restic.example.com.crt;
    ssl_certificate_key /etc/ssl/private/restic.example.com.key;

    location / {
        proxy_pass http://restic_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName restic.example.com
    Redirect permanent / https://restic.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName restic.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/restic.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/restic.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:N/A/
    ProxyPassReverse / http://127.0.0.1:N/A/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend restic_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/restic.pem
    redirect scheme https if !{ ssl_fc }
    default_backend restic_backend

backend restic_backend
    balance roundrobin
    server restic1 127.0.0.1:N/A check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R restic:restic /etc/restic
sudo chmod 750 /etc/restic

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status restic

# View logs
sudo journalctl -u restic -f

# Monitor resource usage
top -p $(pgrep restic)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/restic"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/restic-backup-$DATE.tar.gz" /etc/restic /var/lib/restic

echo "Backup completed: $BACKUP_DIR/restic-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop restic

# Restore from backup
tar -xzf /backup/restic/restic-backup-*.tar.gz -C /

# Start service
sudo systemctl start restic
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u restic -n 100
sudo tail -f /var/log/restic/restic.log

# Check configuration
restic version

# Check permissions
ls -la /etc/restic
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep N/A

# Test connectivity
telnet localhost N/A

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep restic)

# Check disk I/O
iotop -p $(pgrep restic)

# Check connections
ss -an | grep N/A
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  restic:
    image: restic:latest
    ports:
      - "N/A:N/A"
    volumes:
      - ./config:/etc/restic
      - ./data:/var/lib/restic
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update restic

# Debian/Ubuntu
sudo apt update && sudo apt upgrade restic

# Arch Linux
sudo pacman -Syu restic

# Alpine Linux
apk update && apk upgrade restic

# openSUSE
sudo zypper update restic

# FreeBSD
pkg update && pkg upgrade restic

# Always backup before updates
tar -czf /backup/restic-pre-update-$(date +%Y%m%d).tar.gz /etc/restic

# Restart after updates
sudo systemctl restart restic
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/restic

# Clean old logs
find /var/log/restic -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/restic
```

## Additional Resources

- Official Documentation: https://docs.restic.org/
- GitHub Repository: https://github.com/restic/restic
- Community Forum: https://forum.restic.org/
- Best Practices Guide: https://docs.restic.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
