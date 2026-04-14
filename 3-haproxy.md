# Phase 2: Load Balancer Configuration

## HAProxy Setup for Multi-Master Kubernetes API Server

This guide covers the configuration of HAProxy as a load balancer for the Kubernetes API server across three control plane nodes.

---

## Table of Contents
1. [Load Balancer Architecture](#lb-architecture)
2. [Prerequisites](#lb-prerequisites)
3. [HAProxy Installation](#haproxy-installation)
4. [HAProxy Configuration](#haproxy-configuration)
5. [Stats Page Configuration](#stats-configuration)
6. [Service Management](#service-management)
7. [Verification](#lb-verification)
8. [Troubleshooting](#lb-troubleshooting)

---

## Load Balancer Architecture {#lb-architecture}

### HAProxy as API Server Load Balancer

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         LOAD BALANCER ARCHITECTURE                                      │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│                              Client (kubectl / kubelet)                                 │
│                                       │                                                 │
│                                       │ HTTPS :6443                                     │
│                                       ▼                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                           HAProxy Load Balancer (lbone)                         │   │
│   │                              IP: 192.168.29.81                                  │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                    Frontend: kubernetes-api                             │   │   │
│   │   │                    Bind: *:6443 (TCP Mode)                              │   │   │
│   │   └─────────────────────────────────┬───────────────────────────────────────┘   │   │
│   │                                     │                                           │   │
│   │                                     │ Round Robin Load Balancing                │   │
│   │                                     │                                           │   │
│   │   ┌─────────────────────────────────┼───────────────────────────────────────┐   │   │
│   │   │                    Backend: kube-master-nodes                           │   │   │
│   │   │                                                                         │   │   │
│   │   │   ┌─────────────────────────────────────────────────────────────────┐   │   │   │
│   │   │   │  TCP Health Checks (port 6443)                                  │   │   │   │
│   │   │   │  • interval: 10s                                                │   │   │   │
│   │   │   │  • rise: 2 (needs 2 successful checks to mark UP)               │   │   │   │
│   │   │   │  • fall: 2 (needs 2 failed checks to mark DOWN)                 │   │   │   │
│   │   │   └─────────────────────────────────────────────────────────────────┘   │   │   │
│   │   └─────────────────────────────────┬───────────────────────────────────────┘   │   │
│   └─────────────────────────────────────┼───────────────────────────────────────────┘   │
│                                         │                                               │
│            ┌────────────────────────────┼────────────────────────────┐                  │
│            │                            │                            │                  │
│            ▼                            ▼                            ▼                  │
│   ┌─────────────────┐          ┌─────────────────┐          ┌─────────────────┐         │
│   │   masterone     │          │   mastertwo     │          │  masterthree    │         │
│   │   .51:6443      │          │   .52:6443      │          │   .53:6443      │         │
│   │   [ACTIVE]      │          │   [ACTIVE]      │          │   [ACTIVE]      │         │
│   └─────────────────┘          └─────────────────┘          └─────────────────┘         │
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         Stats Page (Optional)                                   │   │
│   │                         Bind: *:8404 (HTTP Mode)                                │   │
│   │                         URL: http://192.168.29.81:8404                          │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Load Balancing Algorithm: Round Robin

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         ROUND ROBIN LOAD DISTRIBUTION                                   │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   Request 1 ──────────────────────────────────────────────► masterone (.51)             │
│                                                                                         │
│   Request 2 ──────────────────────────────────────────────► mastertwo (.52)             │
│                                                                                         │
│   Request 3 ──────────────────────────────────────────────► masterthree (.53)           │
│                                                                                         │
│   Request 4 ──────────────────────────────────────────────► masterone (.51)             │
│                                                                                         │
│   Request 5 ──────────────────────────────────────────────► mastertwo (.52)             │
│                                                                                         │
│   Request 6 ──────────────────────────────────────────────► masterthree (.53)           │
│                                                                                         │
│   ... and so on (cycles through healthy backends)                                       │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites {#lb-prerequisites}

### Node Information

| Setting | Value |
|---------|-------|
| Hostname | lbone |
| IP Address | 192.168.29.81 |
| OS | Ubuntu 22.04 |
| Port (API) | 6443 |
| Port (Stats) | 8404 |

### Backend Control Plane Nodes

| Hostname | IP Address | API Port | Status |
|----------|------------|----------|--------|
| masterone | 192.168.29.51 | 6443 | Pending setup |
| mastertwo | 192.168.29.52 | 6443 | Pending setup |
| masterthree | 192.168.29.53 | 6443 | Pending setup |

---

## HAProxy Installation {#haproxy-installation}

### Step 1: SSH into Load Balancer

```bash
# Connect to lbone
ssh root@192.168.29.81
```

### Step 2: Switch to Root User

```bash
# Switch to root (if not already)
sudo -i
```

### Step 3: Set Hostname (Recommended)

```bash
# Set hostname
hostnamectl set-hostname lbone

# Verify
hostname
```

### Step 4: Update System and Install HAProxy

```bash
# Update package repository
sudo apt-get update -y

# Install HAProxy
sudo apt-get install haproxy -y

# Verify installation
haproxy -v
```

**Expected Output:**
```
HAProxy version 2.4.x
```

---

## 4. HAProxy Configuration {#haproxy-configuration}

### Step 1: Backup Original Configuration

```bash
# Backup original config
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak
```

### Step 2: Configure HAProxy for Kubernetes API

```bash
cat <<EOF >> /etc/haproxy/haproxy.cfg
# =============================================
# Kubernetes API Server Load Balancer
# =============================================

frontend kubernetes-api
         bind *:6443
         mode tcp
         option tcplog
         default_backend kube-master-nodes

backend kube-master-nodes
        mode tcp
        balance roundrobin
        option tcp-check
        default-server inter 10s downinter 5s rise 2 fall 2 slowstart 60s maxconn 250 maxqueue 256 weight 100
        server masterone 192.168.29.51:6443 check
        server mastertwo 192.168.29.52:6443 check
        server masterthree 192.168.29.53:6443 check
EOF
```

### Configuration Parameters Explained

| Parameter | Value | Purpose |
|-----------|-------|---------|
| **Frontend** | | |
| `bind *:6443` | All interfaces, port 6443 | Listen for API server traffic |
| `mode tcp` | TCP mode | Layer 4 load balancing (not HTTP) |
| `option tcplog` | Enable TCP logging | Log connection details |
| `default_backend` | kube-master-nodes | Backend pool name |
| **Backend** | | |
| `mode tcp` | TCP mode | Layer 4 load balancing |
| `balance roundrobin` | Round Robin | Distribute requests evenly |
| `option tcp-check` | TCP health checks | Check if port 6443 is open |
| **Server Options** | | |
| `inter 10s` | 10 seconds | Health check interval |
| `downinter 5s` | 5 seconds | Check interval when DOWN |
| `rise 2` | 2 checks | Successful checks needed to mark UP |
| `fall 2` | 2 checks | Failed checks needed to mark DOWN |
| `slowstart 60s` | 60 seconds | Gradual ramp-up after recovery |
| `maxconn 250` | 250 | Maximum concurrent connections |
| `maxqueue 256` | 256 | Maximum queue size |
| `weight 100` | 100 | Load balancing weight (all equal) |

### Health Check Flow

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         HEALTH CHECK STATE TRANSITIONS                                  │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   [DOWN] ──────────────────────────────────────────────────────────────────────────────►│
│      │                                                                                  │
│      │ Health check every 5s (downinter)                                                │
│      │                                                                                  │
│      ▼                                                                                  │
│   ┌─────────────────┐                                                                   │
│   │ TCP Check :6443 │                                                                   │
│   └────────┬────────┘                                                                   │
│            │                                                                            │
│     ┌──────┴──────┐                                                                     │
│     │             │                                                                     │
│   Success       Failure                                                                 │
│     │             │                                                                     │
│     ▼             ▼                                                                     │
│   rise++        reset rise                                                              │
│     │                                                                                   │
│     │ rise >= 2 ?                                                                       │
│     │                                                                                   │
│     ▼                                                                                   │
│   [UP] ────────────────────────────────────────────────────────────────────────────────►│
│     │                                                                                   │
│     │ Health check every 10s (inter)                                                    │
│     │                                                                                   │
│     ▼                                                                                   │
│   ┌─────────────────┐                                                                   │
│   │ TCP Check :6443 │                                                                   │
│   └────────┬────────┘                                                                   │
│            │                                                                            │
│     ┌──────┴──────┐                                                                     │
│     │             │                                                                     │
│   Success       Failure                                                                 │
│     │             │                                                                     │
│     ▼             ▼                                                                     │
│   reset fall    fall++                                                                  │
│                  │                                                                      │
│                  │ fall >= 2 ?                                                          │
│                  │                                                                      │
│                  ▼                                                                      │
│                [DOWN] ◄──────────────────────────────────────────────────────────────── │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Stats Page Configuration {#stats-configuration}

### Enable HAProxy Statistics Dashboard

```bash
cat <<EOF >> /etc/haproxy/haproxy.cfg
# =============================================
# HAProxy Statistics Dashboard
# =============================================

listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /
    stats refresh 10s
    stats realm HAProxy\ Statistics
    stats auth admin:admin123
EOF
```

**Stats Configuration Parameters:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `bind *:8404` | Port 8404 | Stats page port |
| `mode http` | HTTP mode | Web interface |
| `stats enable` | Enable | Turn on statistics |
| `stats uri /` | Root path | Access at `http://IP:8404/` |
| `stats refresh 10s` | 10 seconds | Auto-refresh interval |
| `stats realm` | HAProxy Statistics | Authentication realm |
| `stats auth` | admin:admin123 | Username:Password (change in production!) |

### Verify Stats Port

```bash
ss -tulnp | grep -i 8404
```

**Expected Output:**
```
tcp   LISTEN 0      4096    0.0.0.0:8404      0.0.0.0:*    users:(("haproxy",pid=24325,fd=7))
```

---

## Service Management {#service-management}

### Restart and Enable HAProxy

```bash
# Restart HAProxy to apply configuration
systemctl restart haproxy

# Enable HAProxy to start on boot
systemctl enable haproxy

# Check service status
systemctl status haproxy --no-pager
```

**Expected Output:**
```
● haproxy.service - HAProxy Load Balancer
     Loaded: loaded (/lib/systemd/system/haproxy.service; enabled)
     Active: active (running) since ...
```

### Verify Ports

```bash
# Check if port 6443 is listening
ss -lntp | grep 6443

# Test connection to port 6443
nc -v localhost 6443
```

**Expected Output:**
```
LISTEN 0      4096         0.0.0.0:6443      0.0.0.0:*    users:(("haproxy",pid=24325,fd=6))

Connection to localhost (127.0.0.1) 6443 port [tcp/*] succeeded!
```

---

## Verification {#lb-verification}

### Complete Verification Checklist

```bash
# 1. Check HAProxy service status
systemctl status haproxy

# 2. Check listening ports
ss -lntp | grep -E "(6443|8404)"

# 3. Check HAProxy configuration syntax
haproxy -c -f /etc/haproxy/haproxy.cfg

# 4. Test API port connectivity
nc -v localhost 6443

# 5. Test stats port connectivity
curl http://localhost:8404

# 6. View HAProxy logs
journalctl -u haproxy -f --lines=20
```

### Stats Page Access

Access the HAProxy statistics dashboard at:
```
http://192.168.29.81:8404
```

**Credentials:**
- Username: `admin`
- Password: `admin123`

### Stats Page Overview

The stats page shows:

| Column | Description |
|--------|-------------|
| **Server** | Backend server name (masterone, mastertwo, masterthree) |
| **Status** | UP (green) or DOWN (red) |
| **Last Chk** | Last health check result |
| **Warnings** | Connection warnings |
| **Session** | Active/Total sessions |
| **Bytes** | Data transferred |

**Note:** Initially, all backend servers will show as **DOWN** (red) because the control plane nodes haven't been configured yet.

---

## Troubleshooting {#lb-troubleshooting}

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| Port 6443 not listening | `ss -lntp \| grep 6443` shows nothing | Check HAProxy config syntax: `haproxy -c -f /etc/haproxy/haproxy.cfg` |
| Config syntax error | HAProxy won't start | Validate config: `haproxy -c -f /etc/haproxy/haproxy.cfg` |
| Backend servers DOWN | Stats page shows red | Normal - control planes not yet configured |
| Stats page not accessible | Connection refused on 8404 | Check firewall: `ufw allow 8404/tcp` |
| Cannot bind port | Address already in use | Check for other services: `ss -lntp \| grep 6443` |

### Configuration Validation

```bash
# Validate HAProxy configuration
haproxy -c -f /etc/haproxy/haproxy.cfg
```

**Expected Output:**
```
Configuration file is valid
```

### View Configuration

```bash
# View full HAProxy configuration
cat /etc/haproxy/haproxy.cfg

# View only Kubernetes-related sections
grep -A20 "kubernetes-api" /etc/haproxy/haproxy.cfg
```

### Firewall Configuration (if enabled)

```bash
# Allow API port
ufw allow 6443/tcp

# Allow Stats port
ufw allow 8404/tcp

# Allow SSH (don't lock yourself out!)
ufw allow 22/tcp

# Enable firewall
ufw enable

# Check status
ufw status
```
