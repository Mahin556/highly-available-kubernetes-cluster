# Dual Load Balancer with Keepalived Configuration

## Complete HAProxy + Keepalived Setup for Full HA Load Balancing

This guide covers the configuration of two HAProxy load balancers with Keepalived for Virtual IP failover, eliminating the load balancer single point of failure.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Prerequisites](#prerequisites)
3. [Package Installation](#package-installation)
4. [Health Check Script](#health-check-script)
5. [Keepalived Configuration](#keepalived-configuration)
6. [HAProxy Configuration](#haproxy-configuration)
7. [Service Management](#service-management)
8. [Verification and Testing](#verification-and-testing)
9. [Failover Testing](#failover-testing)

---

## Architecture Overview {#architecture-overview}

### Dual Load Balancer with Keepalived VIP

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 3: DUAL LOAD BALANCER + KEEPALIVED                             │
│                              Full HA at Load Balancer Layer                             │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│                              Client Traffic (kubectl, kubelet)                          │
│                                          │                                              │
│                                          │ HTTPS :6443                                  │
│                                          ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         Virtual IP (VIP) - Keepalived                           │   │
│   │                            172.16.16.100:6443                                   │   │
│   │                           (Floating IP Address)                                 │   │
│   └──────────────────────────────┬──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│            ┌─────────────────────┴─────────────────────┐                                │
│            │                                           │                                │
│            │ VRRP Protocol (Master/Backup Election)    │                                │
│            │                                           │                                │
│            ▼                                           ▼                                │
│   ┌─────────────────────┐                   ┌─────────────────────┐                     │
│   │      lbone          │                   │      lbtwo          │                     │
│   │   (PRIMARY/MASTER)  │                   │   (BACKUP/SLAVE)    │                     │
│   │   192.168.29.81     │                   │   192.168.29.82     │                     │
│   │                     │                   │                     │                     │
│   │  ┌───────────────┐  │                   │  ┌───────────────┐  │                     │
│   │  │   HAProxy     │  │                   │  │   HAProxy     │  │                     │
│   │  │   (Active)    │  │                   │  │  (Standby)    │  │                     │
│   │  │   Port 6443   │  │                   │  │   Port 6443   │  │                     │
│   │  └───────────────┘  │                   │  └───────────────┘  │                     │
│   │                     │                   │                     │                     │
│   │  ┌───────────────┐  │    VRRP Sync      │  ┌───────────────┐  │                     │
│   │  │  Keepalived   │◄─┼──────────────────►│  │  Keepalived   │  │                     │
│   │  │  State: MASTER│  │                   │  │ State: BACKUP │  │                     │
│   │  │  Priority: 101│  │                   │  │ Priority: 100 │  │                     │
│   │  └───────────────┘  │                   │  └───────────────┘  │                     │
│   │         │           │                   │         │           │                     │
│   │         │ Health    │                   │         │ Health    │                     │
│   │         │ Checks    │                   │         │ Checks    │                     │
│   └─────────┼───────────┘                   └─────────┼───────────┘                     │
│             │                                         │                                 │
│             └──────────────────┬──────────────────────┘                                 │
│                                │                                                        │
│                                │ Load Balanced to Backends                              │
│                                ▼                                                        │
│            ┌───────────────────┼───────────────────┐                                    │
│            │                   │                   │                                    │
│            ▼                   ▼                   ▼                                    │
│   ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐                           │
│   │   masterone     │ │   mastertwo     │ │  masterthree    │                           │
│   │   .51:6443      │ │   .52:6443      │ │   .53:6443      │                           │
│   │   (API Server)  │ │   (API Server)  │ │   (API Server)  │                           │
│   └─────────────────┘ └─────────────────┘ └─────────────────┘                           │
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         ADDITIONAL FEATURES                                     │   │
│   │                                                                                 │   │
│   │   • NodePort HTTP  (80)   → Workers on port 32059                               │   │
│   │   • NodePort HTTPS (443)  → Workers on port 32443                               │   │
│   │   • NodePort Range (30000-35000) → All workers                                  │   │
│   │   • HAProxy Stats Page on port 8404                                             │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites {#prerequisites}

### Node Information

| Hostname | IP Address | Role | Keepalived Priority |
|----------|------------|------|---------------------|
| lbone | 192.168.29.81 | Primary Load Balancer | 101 (MASTER) |
| lbtwo | 192.168.29.82 | Secondary Load Balancer | 100 (BACKUP) |
| VIP | 172.16.16.100 | Virtual IP (Floating) | N/A |

### Control Plane Backends

| Hostname | IP Address | API Port | NodePort HTTP | NodePort HTTPS |
|----------|------------|----------|---------------|----------------|
| masterone | 192.168.29.51 | 6443 | 32059 | 32443 |
| mastertwo | 192.168.29.52 | 6443 | 32059 | 32443 |
| masterthree | 192.168.29.53 | 6443 | 32059 | 32443 |

---

## Package Installation {#package-installation}

Run on **BOTH lbone and lbtwo**:

```bash
# Update package repository
sudo apt-get update -y

# Install HAProxy, Keepalived, and curl
sudo apt-get install -y haproxy keepalived curl

# Verify installations
haproxy -v
keepalived --version
```

**Package Purposes:**

| Package | Purpose |
|---------|---------|
| `haproxy` | TCP load balancer for API server and NodePort traffic |
| `keepalived` | VRRP implementation for Virtual IP failover |
| `curl` | Used in health check scripts |

---

## Health Check Script {#health-check-script}

This script runs on **BOTH LB nodes** to verify HAProxy and VIP health.

### Create Health Check Script

```bash
# Create keepalived directory
mkdir -p /etc/keepalived/

# Create health check script
cat > /etc/keepalived/check_apiserver.sh <<'EOF'
#!/bin/sh

errorExit() {
  echo "*** $@" 1>&2
  exit 1
}

# Check HAProxy locally
curl --silent --max-time 2 --insecure https://localhost:6443/ -o /dev/null \
  || errorExit "HAProxy is not responding on localhost:6443"

# If this node owns the VIP, verify VIP access
if ip addr | grep -q 172.16.16.100; then
  curl --silent --max-time 2 --insecure https://172.16.16.100:6443/ -o /dev/null \
    || errorExit "VIP 172.16.16.100:6443 is not responding"
fi

exit 0
EOF

# Make script executable
chmod +x /etc/keepalived/check_apiserver.sh
```

### Health Check Logic

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         HEALTH CHECK SCRIPT FLOW                                        │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   START                                                                                 │
│     │                                                                                   │
│     ▼                                                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                     Check 1: HAProxy on localhost:6443                          │   │
│   │                                                                                 │   │
│   │   curl --insecure https://localhost:6443/                                       │   │
│   │                                                                                 │   │
│   │   Success ─────────────────────────────────────────────────────────────────────►│   │
│   │   Failure ──► "HAProxy is not responding" ──► EXIT 1                            │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│     │                                                                                   │
│     ▼                                                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                     Check 2: Does this node own the VIP?                        │   │
│   │                                                                                 │   │
│   │   ip addr | grep -q 172.16.16.100                                               │   │
│   │                                                                                 │   │
│   │   No ──────────────────────────────────────────────────────────────────────────►│   │
│   │   Yes ──► curl --insecure https://172.16.16.100:6443/                           │   │
│   │              │                                                                  │   │
│   │              ├── Success ──────────────────────────────────────────────────────►│   │
│   │              └── Failure ──► "VIP not responding" ──► EXIT 1                    │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│     │                                                                                   │
│     ▼                                                                                   │
│   EXIT 0 (Success)                                                                      │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Keepalived Configuration {#keepalived-configuration}

### On LB1 (PRIMARY - lbone)

```bash
cat > /etc/keepalived/keepalived.conf <<'EOF'
vrrp_script check_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 3
    timeout 10
    fall 5
    rise 2
    weight -10
}

vrrp_instance VI_1 {
    state MASTER
    interface eth1
    virtual_router_id 51
    priority 101
    advert_int 1

    authentication {
        auth_type PASS
        auth_pass K8S_LB_SECRET
    }

    virtual_ipaddress {
        172.16.16.100
    }

    track_script {
        check_apiserver
    }
}
EOF
```

### On LB2 (SECONDARY - lbtwo)

```bash
cat > /etc/keepalived/keepalived.conf <<'EOF'
vrrp_script check_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 3
    timeout 10
    fall 5
    rise 2
    weight -10
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth1
    virtual_router_id 51
    priority 100
    advert_int 1

    authentication {
        auth_type PASS
        auth_pass K8S_LB_SECRET
    }

    virtual_ipaddress {
        172.16.16.100
    }

    track_script {
        check_apiserver
    }
}
EOF
```

### Keepalived Configuration Parameters

| Parameter | LB1 Value | LB2 Value | Purpose |
|-----------|-----------|-----------|---------|
| `state` | MASTER | BACKUP | Initial VRRP state |
| `interface` | eth1 | eth1 | Network interface for VRRP |
| `virtual_router_id` | 51 | 51 | Must match on both nodes |
| `priority` | 101 | 100 | Higher = Master (LB1 wins) |
| `advert_int` | 1 | 1 | VRRP advertisement interval (seconds) |
| `auth_pass` | K8S_LB_SECRET | K8S_LB_SECRET | Authentication password |
| `virtual_ipaddress` | 172.16.16.100 | 172.16.16.100 | Floating VIP |

### VRRP Script Parameters

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `interval` | 3 | Check every 3 seconds |
| `timeout` | 10 | Script timeout (seconds) |
| `fall` | 5 | Consecutive failures to mark DOWN |
| `rise` | 2 | Consecutive successes to mark UP |
| `weight` | -10 | Reduce priority on failure |

---

## HAProxy Configuration {#haproxy-configuration}

Run on **BOTH lbone and lbtwo**:

### Main HAProxy Configuration

```bash
cat <<EOF >> /etc/haproxy/haproxy.cfg
# =============================================
# KUBERNETES API SERVER LOAD BALANCER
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

# =============================================
# NODEPORT HTTP (Port 80 → 32059)
# =============================================

frontend http-app
    bind 172.16.16.100:80
    mode tcp
    option tcplog
    default_backend workers-http

backend workers-http
    mode tcp
    balance roundrobin
    option tcp-check
    default-server inter 3s fall 3 rise 2

    server masterone 192.168.29.51:32059 check
    server mastertwo 192.168.29.52:32059 check
    server masterthree 192.168.29.53:32059 check

# =============================================
# NODEPORT HTTPS (Port 443 → 32443)
# =============================================

frontend https-app
    bind 172.16.16.100:443
    mode tcp
    option tcplog
    default_backend workers-https

backend workers-https
    mode tcp
    balance roundrobin
    option tcp-check
    default-server inter 3s fall 3 rise 2

    server masterone 192.168.29.51:32443 check
    server mastertwo 192.168.29.52:32443 check
    server masterthree 192.168.29.53:32443 check

# =============================================
# NODEPORT RANGE (30000-35000)
# =============================================

frontend nodeport-frontend
  bind *:30000-35000
  mode tcp
  option tcplog
  timeout client 10s
  default_backend nodeport-backend

backend nodeport-backend
  mode tcp
  timeout connect 10s
  timeout server 10s
  balance roundrobin

  server masterone 192.168.29.51
  server mastertwo 192.168.29.52
  server masterthree 192.168.29.53
EOF
```

### HAProxy Statistics Dashboard

```bash
cat <<EOF >> /etc/haproxy/haproxy.cfg
# =============================================
# HAPROXY STATISTICS DASHBOARD
# =============================================

listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /
    stats refresh 10s
EOF
```

### HAProxy Configuration Summary

| Frontend | Bind Address | Port | Backend | Purpose |
|----------|--------------|------|---------|---------|
| kubernetes-api | * | 6443 | kube-master-nodes | API server load balancing |
| http-app | 172.16.16.100 | 80 | workers-http | HTTP NodePort traffic |
| https-app | 172.16.16.100 | 443 | workers-https | HTTPS NodePort traffic |
| nodeport-frontend | * | 30000-35000 | nodeport-backend | All NodePort services |
| stats | * | 8404 | (internal) | HAProxy dashboard |

---

## Service Management {#service-management}

Run on **BOTH lbone and lbtwo**:

### Enable and Start Services

```bash
# Enable services to start on boot
systemctl enable haproxy keepalived

# Restart services (or start if not running)
systemctl restart haproxy keepalived

# Check service status
systemctl status haproxy --no-pager
systemctl status keepalived --no-pager
```

### Verify Ports

```bash
# Check if port 6443 is listening (HAProxy API)
ss -lntp | grep 6443

# Check if port 8404 is listening (Stats page)
ss -tulnp | grep -i 8404

# Test local HAProxy connection
nc -v localhost 6443
```

**Expected Output:**
```
LISTEN 0      4096         0.0.0.0:6443      0.0.0.0:*    users:(("haproxy",pid=24325,fd=6))
tcp   LISTEN 0      4096    0.0.0.0:8404      0.0.0.0:*    users:(("haproxy",pid=24325,fd=7))
Connection to localhost (127.0.0.1) 6443 port [tcp/*] succeeded!
```

### Check VIP Location

```bash
# Check which node owns the VIP
ip a | grep 172.16.16.100
```

**On LB1 (MASTER) - Expected:**
```
inet 172.16.16.100/32 scope global eth1
```

**On LB2 (BACKUP) - Expected:**
```
(no output - VIP not present)
```

---

## Verification and Testing {#verification-and-testing}

### Complete Verification Checklist

```bash
# 1. Check HAProxy service
systemctl status haproxy

# 2. Check Keepalived service
systemctl status keepalived

# 3. Verify listening ports
ss -lntp | grep -E "(6443|8404)"

# 4. Check VIP location
ip a | grep 172.16.16.100

# 5. Test API server through VIP
curl -k https://172.16.16.100:6443/livez

# 6. Check Keepalived logs
journalctl -u keepalived -f --lines=20

# 7. Check HAProxy logs
journalctl -u haproxy -f --lines=20
```

### Stats Page Access

| Node | Stats URL |
|------|-----------|
| lbone | `http://192.168.29.81:8404` |
| lbtwo | `http://192.168.29.82:8404` |

**Stats Page Shows:**
- Backend server status (UP/DOWN)
- Session counts
- Bytes transferred
- Health check results

---

## Failover Testing {#failover-testing}

### Test Scenario 1: Manual Failover

```bash
# On LB1 (MASTER) - Stop Keepalived
systemctl stop keepalived

# On LB2 (BACKUP) - Check VIP
ip a | grep 172.16.16.100
```

**Expected Result:**
- VIP moves to LB2 automatically
- Failover time: < 3 seconds

### Test Scenario 2: Restore Primary

```bash
# On LB1 - Restart Keepalived
systemctl start keepalived

# On LB1 - Check VIP
ip a | grep 172.16.16.100
```

**Expected Result:**
- VIP moves back to LB1 (higher priority)
- Seamless failback

### Test Scenario 3: HAProxy Failure

```bash
# On LB1 - Stop HAProxy
systemctl stop haproxy

# Health check script will fail
# Keepalived will reduce priority (weight -10)
# VIP should failover to LB2
```

### Test Scenario 4: Full Connectivity Test

```bash
# From any client - Test through VIP
curl -k https://172.16.16.100:6443/livez

# Should return "ok" regardless of which LB is active
```

---

## Troubleshooting

| Issue | Symptom | Solution |
|-------|---------|----------|
| VIP not appearing | `ip a` shows no VIP | Check Keepalived logs: `journalctl -u keepalived` |
| Split brain | VIP on both nodes | Check VRRP authentication password matches |
| Health check failing | Keepalived flapping | Verify HAProxy is running: `systemctl status haproxy` |
| Port already in use | HAProxy won't start | Check for conflicting services: `ss -lntp \| grep 6443` |
| NodePort not accessible | Connection refused | Verify NodePort service exists on masters |

---

![alt text](image.png)

![alt text](image-1.png)