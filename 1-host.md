# Multi-Master Kubernetes Cluster - Hosts Configuration

## Full HA Control Plane with Load Balancer

This guide covers the `/etc/hosts` configuration for the expanded multi-master Kubernetes cluster architecture.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Node Inventory](#node-inventory)
3. [Hosts Configuration Script](#hosts-configuration)
4. [Verification](#verification)
5. [Network Communication Flow](#network-flow)
6. [Troubleshooting](#troubleshooting)
7. [Idempotent Version](#idempotent-version-prevents-duplicate-entries)

---

## Architecture Overview

### Multi-Master with Load Balancer

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                            MULTI-MASTER KUBERNETES CLUSTER                              │
│                          Full HA Control Plane + Load Balancer                          │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         External etcd Cluster (HA Data Layer)                   │   │
│   │                                                                                 │   │
│   │   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                       │   │
│   │   │   etcdone   │◄───►│   etcdtwo   │◄───►│  etcdthree  │  Raft Consensus       │   │
│   │   │   .61:2379  │     │   .62:2379  │     │   .63:2379  │  Port 2380            │   │
│   │   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘                       │   │
│   │          │                   │                   │                              │   │
│   │          └───────────────────┼───────────────────┘                              │   │
│   │                              │ HTTPS :2379                                      │   │
│   └──────────────────────────────┼──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│                                  ▼                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                          Load Balancer (lbone)                                  │   │
│   │                              .81:6443                                           │   │
│   │                                                                                 │   │
│   │                    HAProxy / Nginx (Layer 4 TCP Load Balancing)                 │   │
│   └──────────────────────────────┬──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│            ┌─────────────────────┼─────────────────────┐                                │
│            │                     │                     │                                │
│            ▼                     ▼                     ▼                                │
│   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐                       │
│   │   masterone     │   │   mastertwo     │   │  masterthree    │                       │
│   │   .51:6443      │   │   .52:6443      │   │   .53:6443      │                       │
│   │                 │   │                 │   │                 │                       │
│   │ API Server      │   │ API Server      │   │ API Server      │                       │
│   │ Controller Mgr  │   │ Controller Mgr  │   │ Controller Mgr  │                       │
│   │ Scheduler       │   │ Scheduler       │   │ Scheduler       │                       │
│   └────────┬────────┘   └────────┬────────┘   └────────┬────────┘                       │
│            │                     │                     │                                │
│            └─────────────────────┼─────────────────────┘                                │
│                                  │                                                      │
│                                  │ HTTPS :6443 (kubelet API)                            │
│                                  ▼                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Worker Node                                        │   │
│   │                            workerone (.71)                                      │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Node Inventory

### Complete Cluster Node List

| Category | Hostname | IP Address | Role | Ports |
|----------|----------|------------|------|-------|
| **etcd Cluster** | etcdone | 192.168.29.61 | etcd member | 2379, 2380 |
| | etcdtwo | 192.168.29.62 | etcd member | 2379, 2380 |
| | etcdthree | 192.168.29.63 | etcd member | 2379, 2380 |
| **Load Balancer** | lbone | 192.168.29.81 | HAProxy/Nginx | 6443 |
| **Control Plane** | masterone | 192.168.29.51 | Kubernetes master | 6443 |
| | mastertwo | 192.168.29.52 | Kubernetes master | 6443 |
| | masterthree | 192.168.29.53 | Kubernetes master | 6443 |
| **Worker** | workerone | 192.168.29.71 | Kubernetes worker | 10250 |

### Total Nodes: 8 VMs

| Layer | Node Count | HA Capable |
|-------|------------|------------|
| etcd | 3 | ✅ (tolerates 1 failure) |
| Load Balancer | 1 | ⚠️ Single point of failure |
| Control Plane | 3 | ✅ (tolerates 1 failure) |
| Worker | 1+ | Scalable |

---

## Hosts Configuration Script

### Step 1: Install sshpass

```bash
# Install sshpass for automated SSH
apt install -y sshpass
```

### Step 2: Define Password and Hosts Content

```bash
PASSWORD="root"

HOSTS_CONTENT=$(cat <<EOF
192.168.29.61 etcdone
192.168.29.62 etcdtwo
192.168.29.63 etcdthree
192.168.29.51 masterone
192.168.29.52 mastertwo
192.168.29.53 masterthree
192.168.29.71 workerone
192.168.29.81 lbone
EOF
)
```

**Hosts Entry Format:**
```
<IP_ADDRESS>    <HOSTNAME>
```

### Step 3: Propagate to All Nodes

```bash
# Loop through all 8 cluster nodes and append hosts entries
for node in 192.168.29.51 192.168.29.52 192.168.29.53 \
            192.168.29.61 192.168.29.62 192.168.29.63 \
            192.168.29.71 192.168.29.81; do
  echo "Configuring /etc/hosts on $node..."
  sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@$node \
    "echo \"$HOSTS_CONTENT\" >> /etc/hosts"
  echo "✓ $node configured"
done
```

**Script Execution Flow:**
```
Configuring /etc/hosts on 192.168.29.51...
✓ 192.168.29.51 configured
Configuring /etc/hosts on 192.168.29.52...
✓ 192.168.29.52 configured
Configuring /etc/hosts on 192.168.29.53...
✓ 192.168.29.53 configured
Configuring /etc/hosts on 192.168.29.61...
✓ 192.168.29.61 configured
Configuring /etc/hosts on 192.168.29.62...
✓ 192.168.29.62 configured
Configuring /etc/hosts on 192.168.29.63...
✓ 192.168.29.63 configured
Configuring /etc/hosts on 192.168.29.71...
✓ 192.168.29.71 configured
Configuring /etc/hosts on 192.168.29.81...
✓ 192.168.29.81 configured
```

---

## Verification

### On Any Node

```bash
# SSH into any node and verify
ssh root@192.168.29.51

# Check hosts file
cat /etc/hosts | grep -E "(etcd|master|worker|lbone)"
```

**Expected Output:**
```
192.168.29.61 etcdone
192.168.29.62 etcdtwo
192.168.29.63 etcdthree
192.168.29.51 masterone
192.168.29.52 mastertwo
192.168.29.53 masterthree
192.168.29.71 workerone
192.168.29.81 lbone
```

### Test Hostname Resolution

```bash
# Test connectivity to all nodes by hostname
for host in etcdone etcdtwo etcdthree masterone mastertwo masterthree workerone lbone; do
  echo -n "$host: "
  ping -c 1 $host > /dev/null 2>&1 && echo "✓ Reachable" || echo "✗ Unreachable"
done
```

**Expected Output:**
```
etcdone: ✓ Reachable
etcdtwo: ✓ Reachable
etcdthree: ✓ Reachable
masterone: ✓ Reachable
mastertwo: ✓ Reachable
masterthree: ✓ Reachable
workerone: ✓ Reachable
lbone: ✓ Reachable
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Hostname not resolving | Verify `/etc/hosts` has all entries |
| SSH connection refused | Ensure SSH service is running on remote node |
| Permission denied | Verify root password is correct |
| Duplicate entries | Use idempotent version of script |

---

## Idempotent Version (Prevents Duplicate Entries)

```bash
for node in 192.168.29.51 192.168.29.52 192.168.29.53 \
            192.168.29.61 192.168.29.62 192.168.29.63 \
            192.168.29.71 192.168.29.81; do
  sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@$node << 'EOF'
    grep -q "192.168.29.61 etcdone" /etc/hosts || {
      cat >> /etc/hosts << 'HOSTS'
192.168.29.61 etcdone
192.168.29.62 etcdtwo
192.168.29.63 etcdthree
192.168.29.51 masterone
192.168.29.52 mastertwo
192.168.29.53 masterthree
192.168.29.71 workerone
192.168.29.81 lbone
HOSTS
    }
EOF
done
```
