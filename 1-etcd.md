# First: Setting Up a Highly Available etcd Cluster

## Table of Contents
1. [Introduction to etcd](#introduction)
2. [Architecture Overview](#architecture)
3. [Prerequisites](#prerequisites)
4. [Certificate Management](#certificates)
5. [Step-by-Step Implementation](#implementation)
6. [Verification & Testing](#verification)
7. [High Availability Concepts](#ha-concepts)
8. [Troubleshooting](#troubleshooting)

---

## Introduction to etcd {#introduction}

### What is etcd?
**etcd** is a distributed, reliable key-value store that is simple, secure, and fast. It's the primary datastore for Kubernetes, storing all cluster data including:
- Cluster state and configuration
- Service discovery information
- Secrets and ConfigMaps
- Pod scheduling information
- Node and namespace metadata

### Key Features
| Feature | Description |
|---------|-------------|
| **Distributed** | Runs on multiple nodes for high availability |
| **Consistent** | Uses Raft consensus algorithm for data consistency |
| **Watchable** | Clients can watch for changes to specific keys |
| **Secure** | Supports TLS encryption and client certificate authentication |
| **Fast** | Benchmarked at 10,000 writes/second |

### Why High Availability Matters
A single etcd node represents a **Single Point of Failure (SPOF)**. If that node fails:
- Kubernetes API server cannot function
- No new pods can be scheduled
- Cluster state becomes read-only
- Existing workloads continue but cannot be modified

---

## Architecture Overview {#architecture}

### Raft Consensus Algorithm

```
┌─────────────────────────────────────────────────────────────┐
│                    Raft Consensus Overview                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│   ┌─────────┐      ┌─────────┐      ┌─────────┐             │
│   │ Leader  │◄────►│Follower │◄────►│Follower │             │
│   │ (Node1) │      │ (Node2) │      │ (Node3) │             │
│   └────┬────┘      └─────────┘      └─────────┘             │
│        │                                                      │
│        │ Writes go through Leader                            │
│        ▼                                                      │
│   ┌─────────────────────────────────────────┐                │
│   │         Quorum = (N/2) + 1               │                │
│   │         For 3 nodes: 2 nodes needed      │                │
│   └─────────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

### Cluster Requirements

| Component | Minimum | Recommended | Purpose |
|-----------|---------|-------------|---------|
| **etcd Nodes** | 3 | 3 or 5 | Odd number for quorum |
| **CPU** | 2 cores | 4+ cores | Handle concurrent requests |
| **RAM** | 2 GB | 8+ GB | Store cluster data |
| **Disk** | SSD | NVMe SSD | Fast write performance |
| **Network** | 1 Gbps | 10 Gbps | Low latency between nodes |

### Network Ports

```
┌──────────────────────────────────────────────────────────────┐
│                    etcd Port Requirements                      │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│   Port 2379 ──────────────────────────────────────────────┐   │
│   │ Client Communication (API Server, etcdctl)             │   │
│   │ Protocol: HTTPS (with TLS)                             │   │
│   └────────────────────────────────────────────────────────┘   │
│                                                                │
│   Port 2380 ──────────────────────────────────────────────┐   │
│   │ Peer Communication (between etcd members)              │   │
│   │ Protocol: HTTPS (with TLS)                             │   │
│   │ Used for: Raft messages, snapshots, leader election    │   │
│   └────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

### Cluster Topology

```
┌─────────────────────────────────────────────────────────────────┐
│                    3-Node etcd Cluster                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────┐                                          │
│   │  Kubernetes       │                                         │
│   │  API Server       │                                         │
│   │  (Master Node)    │                                         │
│   └────────┬─────────┘                                          │
│            │                                                     │
│            │ Client Certificates                                 │
│            ▼                                                     │
│   ┌────────────────────────────────────────────────┐            │
│   │              Load Balancer (Optional)           │            │
│   └────────┬───────────────┬───────────────┬───────┘            │
│            │               │               │                     │
│            ▼               ▼               ▼                     │
│   ┌────────────┐    ┌────────────┐    ┌────────────┐           │
│   │  ETCD-1    │◄──►│  ETCD-2    │◄──►│  ETCD-3    │           │
│   │  Leader    │    │  Follower  │    │  Follower  │           │
│   │  .61       │    │  .62       │    │  .63       │           │
│   └────────────┘    └────────────┘    └────────────┘           │
│         ▲                  ▲                  ▲                  │
│         └──────────────────┴──────────────────┘                  │
│                   Peer Communication (2380)                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites {#prerequisites}

### Infrastructure Requirements

| Resource | Specification |
|----------|---------------|
| **etcd Node 1** | Ubuntu 22.04/24.04, IP: 192.168.29.61 |
| **etcd Node 2** | Ubuntu 22.04/24.04, IP: 192.168.29.62 |
| **etcd Node 3** | Ubuntu 22.04/24.04, IP: 192.168.29.63 |


### Hostname Configuration
```bash
# On each node, set appropriate hostname
# Node 1
hostnamectl set-hostname etcdone

# Node 2
hostnamectl set-hostname etcdtwo

# Node 3
hostnamectl set-hostname etcdthree
```

### Firewall Rules
```bash
# On each etcd node
ufw allow 2379/tcp  # Client port
ufw allow 2380/tcp  # Peer port
ufw allow 22/tcp    # SSH
```

---

## Certificate Management {#certificates}

### PKI (Public Key Infrastructure) Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Certificate Hierarchy                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    ┌─────────────────┐                          │
│                    │  Certificate    │                          │
│                    │  Authority (CA) │                          │
│                    │  ca.pem         │                          │
│                    │  ca-key.pem     │                          │
│                    └────────┬────────┘                          │
│                             │                                    │
│           ┌─────────────────┼─────────────────┐                 │
│           │                 │                 │                  │
│           ▼                 ▼                 ▼                  │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│   │ Server Certs │  │ Client Certs │  │  Peer Certs  │        │
│   │ etcd.pem     │  │ apiserver-   │  │ etcd.pem     │        │
│   │ etcd-key.pem │  │ etcd-client  │  │ etcd-key.pem │        │
│   │              │  │ .pem         │  │              │        │
│   └──────────────┘  └──────────────┘  └──────────────┘        │
│         │                  │                  │                  │
│         ▼                  ▼                  ▼                  │
│   Client->Server     API Server->etcd    etcd<->etcd            │
│   Communication      Communication       Communication           │
└─────────────────────────────────────────────────────────────────┘
```

### Certificate Types and Purposes

| Certificate | Purpose | Used By | Location |
|-------------|---------|---------|----------|
| **ca.pem** | Root CA certificate | All components | All nodes |
| **ca-key.pem** | CA private key (KEEP SECURE!) | CA only | CA machine |
| **etcd.pem** | Server/Peer certificate | etcd nodes | /etc/etcd/pki/ |
| **etcd-key.pem** | Private key for etcd | etcd nodes | /etc/etcd/pki/ |
| **apiserver-etcd-client.pem** | Client certificate | kube-apiserver | /etc/kubernetes/pki/etcd/ |
| **apiserver-etcd-client-key.pem** | Client private key | kube-apiserver | /etc/kubernetes/pki/etcd/ |

---

## Step-by-Step Implementation {#implementation}

### Phase 1: Certificate Generation (on CA Machine)

#### Install CFSSL Tools
```bash
# Update package list
sudo apt update

# Install cfssl packages
sudo apt install golang-cfssl -y

# Verify installation
cfssl version
# Expected output: Version: 1.6.x
```

**What is CFSSL?**
- **CFSSL** (CloudFlare's SSL toolkit) is a tool for signing, verifying, and bundling TLS certificates
- It's the standard tool used in Kubernetes the-hard-way setups
- Provides programmatic certificate generation

#### Generate CA Certificate
* We then use this CA to create other TLS certificates
```bash
# Create CA configuration
cat > ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "8760h"  // 1 year (365 days × 24 hours)
        },
        "profiles": {
            "etcd": {
                "expiry": "8760h",
                "usages": [
                    "signing",           // Can sign other certificates
                    "key encipherment",  // Can encrypt keys
                    "server auth",       // Server authentication
                    "client auth"        // Client authentication
                ]
            }
        }
    }
}
EOF

# Create CA CSR (Certificate Signing Request)
cat > ca-csr.json <<EOF
{
  "CN": "etcd cluster",  // Common Name - identifies the CA
  "key": {
    "algo": "rsa",       // RSA algorithm
    "size": 2048         // 2048-bit key (recommended minimum)
  },
  "names": [
    {
      "C": "IN",          // Country
      "L": "India",       // Locality/City
      "O": "Kubernetes",  // Organization
      "OU": "etcd-ca",    // Organizational Unit
      "ST": "Rajasthan"   // State/Province
    }
  ]
}
EOF

# Generate CA certificate
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```

**Generated Files:**
- `ca.pem` - CA public certificate (distribute to all nodes)
- `ca-key.pem` - CA private key (keep secure, never distribute!)
- `ca.csr` - Certificate signing request (can be discarded)

#### Generate etcd Server/Peer Certificates
```bash
# Set IP addresses
export ETCD1_IP=192.168.29.61
export ETCD2_IP=192.168.29.62
export ETCD3_IP=192.168.29.63

# Create etcd CSR
cat > etcd-csr.json <<EOF
{
  "CN": "etcd",
  "hosts": [
    "localhost",
    "127.0.0.1",
    "${ETCD1_IP}",
    "${ETCD2_IP}",
    "${ETCD3_IP}"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "India",
      "O": "Kubernetes",
      "OU": "etcd",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Generate etcd certificates
cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=etcd \
  etcd-csr.json | cfssljson -bare etcd
```

**Important:** 
* The `hosts` field must include:
  - All etcd node IPs
  - localhost/127.0.0.1 for local connections
  - Any load balancer IPs (if used)

* This will generate these files:
  - etcd.pem
  - etcd-key.pem


#### Generate API Server Client Certificate
```bash
# Create client configuration (different profile)
cat > ca-config1.json <<EOF
{
  "signing": {
    "default": {
      "expiry": "8760h"
    },
    "profiles": {
      "etcd": {
        "expiry": "8760h",
        "usages": [
          "signing",
          "key encipherment",
          "client auth"
        ]
      }
    }
  }
}
EOF

# Create client CSR
cat > apiserver-etcd-client-csr.json <<EOF
{
  "CN": "kube-apiserver-etcd-client",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "Jaipur",
      "O": "Kubernetes",
      "OU": "ControlPlane",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Generate client certificate
cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config1.json \
  -profile=etcd \
  apiserver-etcd-client-csr.json | cfssljson -bare apiserver-etcd-client

# Verify the certificate usage
openssl x509 -in apiserver-etcd-client.pem -noout -text | grep -A2 "Extended Key Usage"
```

**Expected Output:**
```
Extended Key Usage:
    TLS Web Client Authentication
```

### Phase 2: Distribute Certificates

#### To etcd Nodes
```bash
# Define etcd nodes
declare -a NODES=(192.168.29.61 192.168.29.62 192.168.29.63)

# Copy certificates to each node
for node in "${NODES[@]}"; do
  echo "Copying certificates to $node..."
  
  # Create directory
  ssh root@"$node" "mkdir -p /etc/etcd/pki"
  
  # Copy certificates
  scp ca.pem etcd.pem etcd-key.pem root@"$node":/etc/etcd/pki/
  
  # Set permissions
  ssh root@"$node" "chmod 644 /etc/etcd/pki/ca.pem"
  ssh root@"$node" "chmod 644 /etc/etcd/pki/etcd.pem"
  ssh root@"$node" "chmod 600 /etc/etcd/pki/etcd-key.pem"
done
```

**Permission Explanation:**
| File | Permission | Reason |
|------|------------|--------|
| ca.pem | 644 (rw-r--r--) | Public certificate, readable by all |
| etcd.pem | 644 (rw-r--r--) | Public certificate, readable by all |
| etcd-key.pem | 600 (rw-------) | Private key, readable only by owner |

#### To Master Node (for API Server)
```bash
# Create directory on master
ssh root@192.168.29.51 "mkdir -p /etc/kubernetes/pki/etcd/"

# Copy client certificates
scp ca.pem \
    apiserver-etcd-client.pem \
    apiserver-etcd-client-key.pem \
    root@192.168.29.51:/etc/kubernetes/pki/etcd/

# Set permissions
ssh root@192.168.29.51 "chmod 644 /etc/kubernetes/pki/etcd/ca.pem"
ssh root@192.168.29.51 "chmod 644 /etc/kubernetes/pki/etcd/apiserver-etcd-client.pem"
ssh root@192.168.29.51 "chmod 600 /etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem"
```

### Phase 3: Install etcd on Each Node

#### Download and Install Binaries
```bash
# On each etcd node (192.168.29.61, .62, .63)
ETCD_VER=v3.5.21

# Download etcd
wget -q --show-progress "https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz"

# Extract
tar -zxf etcd-${ETCD_VER}-linux-amd64.tar.gz

# Install binaries
mv etcd-${ETCD_VER}-linux-amd64/etcd* /usr/local/bin/

# Clean up
rm -rf etcd*

# Verify installation
etcd --version
etcdctl version
```

**Binary Files:**
- `etcd` - The etcd server daemon
- `etcdctl` - Command-line client for etcd
- `etcdutl` - Utility tool for etcd operations

### Phase 4: Configure etcd Service

#### Node 1 Configuration (192.168.29.61)
```bash
# Set environment variables
export ETCD1_IP=192.168.29.61
export ETCD2_IP=192.168.29.62
export ETCD3_IP=192.168.29.63
export ETCD_NODE_NAME=$(hostname -s)

# Create data directory
mkdir -p /var/lib/etcd/

# Create systemd service file
cat > /etc/systemd/system/etcd.service <<EOF
[Unit]
Description=etcd - distributed key-value store
Documentation=https://etcd.io/docs
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} \\
  --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcd.pem \\
  --key-file=/etc/etcd/pki/etcd-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcd.pem \\
  --peer-key-file=/etc/etcd/pki/etcd-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth=true \\
  --client-cert-auth=true \\
  --initial-advertise-peer-urls https://${ETCD1_IP}:2380 \\
  --listen-peer-urls https://${ETCD1_IP}:2380 \\
  --listen-client-urls https://${ETCD1_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD1_IP}:2379 \\
  --initial-cluster-token etcd-cluster-1 \\
  --initial-cluster etcdone=https://${ETCD1_IP}:2380,etcdtwo=https://${ETCD2_IP}:2380,etcdthree=https://${ETCD3_IP}:2380 \\
  --initial-cluster-state new
Restart=on-failure
RestartSec=5
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd and start etcd
systemctl daemon-reload
systemctl enable --now etcd
```

#### Configuration Parameter Explanation

| Parameter | Purpose | Example Value |
|-----------|---------|---------------|
| `--name` | Unique node identifier | etcdone |
| `--data-dir` | Where etcd stores data | /var/lib/etcd |
| `--cert-file` | Server certificate | /etc/etcd/pki/etcd.pem |
| `--key-file` | Server private key | /etc/etcd/pki/etcd-key.pem |
| `--trusted-ca-file` | CA for client verification | /etc/etcd/pki/ca.pem |
| `--client-cert-auth` | Enable client cert auth | true |
| `--listen-client-urls` | Where etcd listens | https://IP:2379 |
| `--advertise-client-urls` | URL advertised to clients | https://IP:2379 |
| `--listen-peer-urls` | Peer communication port | https://IP:2380 |
| `--initial-advertise-peer-urls` | Peer URL for other members | https://IP:2380 |
| `--initial-cluster` | All cluster members | etcdone=https://IP1:2380,... |
| `--initial-cluster-state` | "new" for first boot | new |
| `--initial-cluster-token` | Unique cluster identifier | etcd-cluster-1 |

#### Node 2 Configuration (192.168.29.62)
```bash
# Same as Node 1, but note the IP change in advertise URLs
export ETCD1_IP=192.168.29.61
export ETCD2_IP=192.168.29.62
export ETCD3_IP=192.168.29.63
export ETCD_NODE_NAME=$(hostname -s)

mkdir -p /var/lib/etcd/

cat > /etc/systemd/system/etcd.service <<EOF
[Unit]
Description=etcd - distributed key-value store
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} \\
  --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcd.pem \\
  --key-file=/etc/etcd/pki/etcd-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcd.pem \\
  --peer-key-file=/etc/etcd/pki/etcd-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth=true \\
  --client-cert-auth=true \\
  --initial-advertise-peer-urls https://${ETCD2_IP}:2380 \\
  --listen-peer-urls https://${ETCD2_IP}:2380 \\
  --listen-client-urls https://${ETCD2_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD2_IP}:2379 \\
  --initial-cluster-token etcd-cluster-1 \\
  --initial-cluster etcdone=https://${ETCD1_IP}:2380,etcdtwo=https://${ETCD2_IP}:2380,etcdthree=https://${ETCD3_IP}:2380 \\
  --initial-cluster-state new
Restart=on-failure
RestartSec=5
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now etcd
```

#### Node 3 Configuration (192.168.29.63)
```bash
# Same pattern, using ETCD3_IP
export ETCD1_IP=192.168.29.61
export ETCD2_IP=192.168.29.62
export ETCD3_IP=192.168.29.63
export ETCD_NODE_NAME=$(hostname -s)

mkdir -p /var/lib/etcd/

cat > /etc/systemd/system/etcd.service <<EOF
[Unit]
Description=etcd - distributed key-value store
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} \\
  --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcd.pem \\
  --key-file=/etc/etcd/pki/etcd-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcd.pem \\
  --peer-key-file=/etc/etcd/pki/etcd-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth=true \\
  --client-cert-auth=true \\
  --initial-advertise-peer-urls https://${ETCD3_IP}:2380 \\
  --listen-peer-urls https://${ETCD3_IP}:2380 \\
  --listen-client-urls https://${ETCD3_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD3_IP}:2379 \\
  --initial-cluster-token etcd-cluster-1 \\
  --initial-cluster etcdone=https://${ETCD1_IP}:2380,etcdtwo=https://${ETCD2_IP}:2380,etcdthree=https://${ETCD3_IP}:2380 \\
  --initial-cluster-state new
Restart=on-failure
RestartSec=5
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now etcd
```

---

## 6. Verification & Testing {#verification}

### Check Cluster Health

#### HTTP Endpoint Check (No TLS)
```bash
# Check member list
etcdctl --endpoints=http://192.168.29.61:2379 member list --write-out=table

# Check endpoint status
etcdctl --endpoints=http://192.168.29.61:2379 endpoint status --write-out=table
```

**Expected Output:**
```
+------------------+---------+---------+-----------+------------+-----------+------------+
|     ENDPOINT     |    ID   | VERSION | DB SIZE   | IS LEADER  | RAFT TERM | RAFT INDEX |
+------------------+---------+---------+-----------+------------+-----------+------------+
| 192.168.29.61:2379 | abc... | 3.5.21  | 20 kB     | true       |         2 |          8 |
+------------------+---------+---------+-----------+------------+-----------+------------+
```

#### HTTPS Endpoint Check (With TLS)
```bash
# On any etcd node
etcdctl --endpoints=https://192.168.29.61:2379 \
  --cacert=/etc/etcd/pki/ca.pem \
  --cert=/etc/etcd/pki/etcd.pem \
  --key=/etc/etcd/pki/etcd-key.pem \
  member list --write-out=table

etcdctl --endpoints=https://192.168.29.62:2379 \
  --cacert=/etc/etcd/pki/ca.pem \
  --cert=/etc/etcd/pki/etcd.pem \
  --key=/etc/etcd/pki/etcd-key.pem \
  endpoint status --write-out=table

etcdctl --endpoints=https://192.168.29.63:2379 \
  --cacert=/etc/etcd/pki/ca.pem \
  --cert=/etc/etcd/pki/etcd.pem \
  --key=/etc/etcd/pki/etcd-key.pem \
  endpoint status --write-out=table
```

### Set Environment Variables for Easier Access
```bash
# HTTP (for testing only)
export ENDPOINTS=http://192.168.29.61:2379,http://192.168.29.62:2379,http://192.168.29.63:2379

# HTTPS (recommended for production)
export ENDPOINTS=https://192.168.29.61:2379,https://192.168.29.62:2379,https://192.168.29.63:2379
export ETCDCTL_CACERT=/etc/etcd/pki/ca.pem
export ETCDCTL_CERT=/etc/etcd/pki/etcd.pem
export ETCDCTL_KEY=/etc/etcd/pki/etcd-key.pem
```

### Basic CRUD Operations

#### Write Data
```bash
# Store a key-value pair
etcdctl --endpoints=$ENDPOINTS put name "alok-srivastava"
# Output: OK

# Store with TTL (Time To Live)
etcdctl --endpoints=$ENDPOINTS put session "temp-data" --lease=60
```

#### Read Data
```bash
# Get single key
etcdctl --endpoints=$ENDPOINTS get name
# Output:
# name
# alok-srivastava

# Get with prefix
etcdctl --endpoints=$ENDPOINTS get --prefix "na"
# Returns all keys starting with "na"

# Get all keys
etcdctl --endpoints=$ENDPOINTS get "" --prefix --keys-only
```

#### Delete Data
```bash
# Delete single key
etcdctl --endpoints=$ENDPOINTS del name
# Output: 1

# Delete with prefix
etcdctl --endpoints=$ENDPOINTS del --prefix "test"
```

### Watch for Changes
```bash
# Terminal 1: Watch for changes
etcdctl --endpoints=$ENDPOINTS watch name

# Terminal 2: Make changes
etcdctl --endpoints=$ENDPOINTS put name "new-value"
etcdctl --endpoints=$ENDPOINTS put name "updated-value"
```

**Terminal 1 Output:**
```
PUT
name
new-value
PUT
name
updated-value
```

---

## 7. High Availability Concepts {#ha-concepts}

### Raft Consensus Deep Dive

```
┌─────────────────────────────────────────────────────────────────┐
│                    Raft State Machine                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Node States:                                                   │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐                     │
│   │ Leader  │◄──►│Follower │◄──►│Candidate│                     │
│   └─────────┘    └─────────┘    └─────────┘                     │
│                                                                  │
│   Leader Election Process:                                       │
│   1. No heartbeat received → Become Candidate                    │
│   2. Increment term, vote for self                               │
│   3. Request votes from others                                   │
│   4. Majority votes received → Become Leader                     │
│   5. Send heartbeats to maintain leadership                      │
│                                                                  │
│   Write Process:                                                 │
│   Client ──Write──► Leader                                       │
│                     │                                            │
│                     ▼                                            │
│            Append to local log                                   │
│                     │                                            │
│                     ▼                                            │
│         Send AppendEntries to followers                          │
│                     │                                            │
│                     ▼                                            │
│         Wait for quorum acknowledgment                           │
│                     │                                            │
│                     ▼                                            │
│         Commit and apply to state machine                        │
│                     │                                            │
│                     ▼                                            │
│         Respond to client                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Quorum and Fault Tolerance

| Cluster Size | Quorum Required | Fault Tolerance | Max Failed Nodes |
|--------------|-----------------|-----------------|------------------|
| 1 | 1 | 0 | 0 |
| 2 | 2 | 0 | 0 (no fault tolerance!) |
| **3** | **2** | **1** | **1** |
| 4 | 3 | 1 | 1 |
| **5** | **3** | **2** | **2** |
| 6 | 4 | 2 | 2 |
| **7** | **4** | **3** | **3** |

**Why Odd Numbers?**
- Even-sized clusters have same fault tolerance as odd-sized but require more nodes
- 4 nodes tolerate 1 failure (same as 3 nodes)
- Always use odd numbers: 3, 5, or 7

### Failure Scenarios

#### Scenario 1: One Node Fails (3-node cluster)
```
Initial: [Leader] [Follower] [Follower]
              ✓         ✓          ✓

After failure of one follower:
         [Leader] [Follower] [DOWN]
              ✓         ✓          ✗
         
Quorum: 2/3 nodes healthy → Cluster operational
```

#### Scenario 2: Two Nodes Fail (3-node cluster)
```
Initial: [Leader] [Follower] [Follower]
              ✓         ✓          ✓

After failure of two nodes:
         [Leader] [DOWN] [DOWN]
              ✓         ✗          ✗
         
Quorum: 1/3 nodes healthy → Quorum lost
Cluster becomes read-only/unavailable
```

### Testing High Availability

#### Test 1: Cross-Node Replication
```bash
# Write to node 1
etcdctl --endpoints=https://192.168.29.61:2379 put age 19

# Read from node 2
etcdctl --endpoints=https://192.168.29.62:2379 get age
# Should return: age / 19
```

#### Test 2: Single Node Failure
```bash
# Power off etcd-2 (192.168.29.62)
ssh root@192.168.29.62 "poweroff"

# Check cluster status (on node 1 or 3)
etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table
# Shows: 2 nodes healthy

etcdctl --endpoints=$ENDPOINTS endpoint health --write-out=table
# Shows: 2 nodes healthy, 1 unhealthy

# Write new data (should succeed)
etcdctl --endpoints=$ENDPOINTS put bike "harley-davidson"
etcdctl --endpoints=$ENDPOINTS get bike

# Bring node 2 back online
# Cluster auto-heals and syncs data
```

#### Test 3: Quorum Loss
```bash
# Power off etcd-2 AND etcd-3
# Only etcd-1 remains

# Try to read data (may fail)
etcdctl --endpoints=$ENDPOINTS get bike
# Error: context deadline exceeded / no quorum

# Check status
etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table
# Shows only 1 node, cluster unavailable
```

### Leader Election Observation
```bash
# Check current leader
etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table

# Watch leader changes
watch -n 1 'etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table | grep true'

# Stop current leader, observe new leader election
# The IS LEADER flag moves to another node within seconds
```

---

## 8. Troubleshooting {#troubleshooting}

### Common Issues and Solutions

#### Issue 1: etcd Won't Start
```bash
# Check service status
systemctl status etcd

# Check logs
journalctl -u etcd -f

# Common causes:
# - Certificate permissions incorrect
# - IP address mismatch in config
# - Port already in use
# - Data directory permissions
```

#### Issue 2: Certificate Errors
```bash
# Verify certificate validity
openssl x509 -in /etc/etcd/pki/etcd.pem