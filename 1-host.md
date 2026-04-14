```bash
apt install -y sshpass

PASSWORD="root"

HOSTS_CONTENT=$(cat <<EOF

EOF
)

for node in 192.168.29.51 192.168.29.52 192.168.29.53 192.168.29.61 192.168.29.62 192.168.29.63 192.168.29.71 192.168.29.81 192.168.29.82; do
  sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@$node "echo \"$HOSTS_CONTENT\" >> /etc/hosts"
done
```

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

---

## Architecture Overview {#architecture-overview}

### Multi-Master with Load Balancer

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                          FULL HA KUBERNETES CLUSTER                                     │
│               Dual Load Balancers + Keepalived (Zero Single Point of Failure)           │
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
│   │                         Virtual IP (VIP) - Keepalived                           │   │
│   │                            192.168.29.80:6443                                   │   │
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
│   │  └───────────────┘  │                   │  └───────────────┘  │                     │
│   │                     │                   │                     │                     │
│   │  ┌───────────────┐  │    VRRP Sync      │  ┌───────────────┐  │                     │
│   │  │  Keepalived   │◄─┼──────────────────►│  │  Keepalived   │  │                     │
│   │  │  Priority: 100│  │                   │  │  Priority: 90 │  │                     │
│   │  └───────────────┘  │                   │  └───────────────┘  │                     │
│   │         │           │                   │         │           │                     │
│   │         │ Health    │                   │         │ Health    │                     │
│   │         │ Checks    │                   │         │ Checks    │                     │
│   └─────────┼───────────┘                   └─────────┼───────────┘                     │
│             │                                         │                                 │
│             └──────────────────┬──────────────────────┘                                 │
│                                │                                                        │
│            ┌───────────────────┼───────────────────┐                                    │
│            │                   │                   │                                    │
│            ▼                   ▼                   ▼                                    │
│   ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐                           │
│   │   masterone     │ │   mastertwo     │ │  masterthree    │                           │
│   │   .51:6443      │ │   .52:6443      │ │   .53:6443      │                           │
│   │                 │ │                 │ │                 │                           │
│   │ API Server      │ │ API Server      │ │ API Server      │                           │
│   │ Controller Mgr  │ │ Controller Mgr  │ │ Controller Mgr  │                           │
│   │ Scheduler       │ │ Scheduler       │ │ Scheduler       │                           │
│   └────────┬────────┘ └────────┬────────┘ └────────┬────────┘                           │
│            │                   │                   │                                    │
│            └───────────────────┼───────────────────┘                                    │
│                                │                                                        │
│                                │ HTTPS :6443 (kubelet API)                              │
│                                ▼                                                        │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Worker Nodes                                       │   │
│   │                                                                                 │   │
│   │   ┌─────────────────┐         ┌─────────────────┐                               │   │
│   │   │   workerone     │         │   workertwo     │  ... (scalable)               │   │
│   │   │   .71           │         │   .72           │                               │   │
│   │   │                 │         │                 │                               │   │
│   │   │ kubelet connects│         │ kubelet connects│                               │   │
│   │   │ to VIP: .80:6443│         │ to VIP: .80:6443│                               │   │
│   │   └─────────────────┘         └─────────────────┘                               │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Node Inventory Table

| Category | Hostname | IP Address | Role | Ports | Priority |
|----------|----------|------------|------|-------|----------|
| **etcd Cluster** | etcdone | 192.168.29.61 | etcd member | 2379, 2380 | - |
| | etcdtwo | 192.168.29.62 | etcd member | 2379, 2380 | - |
| | etcdthree | 192.168.29.63 | etcd member | 2379, 2380 | - |
| **Load Balancer** | lbone | 192.168.29.81 | HAProxy (Primary) | 6443, 8404 | 100 |
| | lbtwo | 192.168.29.82 | HAProxy (Backup) | 6443, 8404 | 90 |
| | VIP | 192.168.29.80 | Virtual IP (Keepalived) | 6443 | - |
| **Control Plane** | masterone | 192.168.29.51 | Kubernetes master | 6443 | - |
| | mastertwo | 192.168.29.52 | Kubernetes master | 6443 | - |
| | masterthree | 192.168.29.53 | Kubernetes master | 6443 | - |
| **Worker** | workerone | 192.168.29.71 | Kubernetes worker | 10250 | - |
| | workertwo | 192.168.29.72 | Kubernetes worker | 10250 | - |

---

## Hosts Configuration Script {#hosts-configuration}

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
192.168.29.82 lbtwo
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
            192.168.29.71 192.168.29.81 192.168.29.82; do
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
Configuring /etc/hosts on 192.168.29.82...
✓ 192.168.29.82 configured
```

---

## Verification {#verification}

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
192.168.29.82 lbtwo
```

### Test Hostname Resolution

```bash
# Test connectivity to all nodes by hostname
for host in etcdone etcdtwo etcdthree masterone mastertwo masterthree workerone lbone lbtwo; do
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
lbtwo: ✓ Reachable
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
            192.168.29.71 192.168.29.81 192.168.29.82; do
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
192.168.29.82 lbtwo
HOSTS
    }
EOF
done
```