# Multi-Master Kubernetes - Certificate Management

## Table of Contents
1. [Certificate Architecture for Multi-Master](#certificate-architecture)
2. [Prerequisites](#prerequisites)
3. [Certificate Generation](#certificate-generation)
4. [Certificate Distribution](#certificate-distribution)
5. [etcd Cluster Setup](#etcd-cluster-setup)
6. [Verification](#verification)

---

## Certificate Architecture for Multi-Master {#certificate-architecture}

### PKI Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: MULTI-MASTER CERTIFICATE ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                           │
│                         ┌─────────────────────────────┐                                   │
│                         │     Root Certificate         │                                   │
│                         │      Authority (CA)          │                                   │
│                         │                             │                                   │
│                         │  ca.pem (Public)            │                                   │
│                         │  ca-key.pem (Private)       │                                   │
│                         └──────────────┬──────────────┘                                   │
│                                        │                                                  │
│         ┌──────────────────────────────┼──────────────────────────────┐                   │
│         │                              │                              │                   │
│         ▼                              ▼                              ▼                   │
│  ┌─────────────────┐          ┌─────────────────┐          ┌─────────────────┐           │
│  │  etcdone Cert   │          │  etcdtwo Cert   │          │ etcdthree Cert  │           │
│  │                 │          │                 │          │                 │           │
│  │ etcdone.pem     │          │ etcdtwo.pem     │          │ etcdthree.pem   │           │
│  │ etcdone-key.pem │          │ etcdtwo-key.pem │          │ etcdthree-key.pem│          │
│  └─────────────────┘          └─────────────────┘          └─────────────────┘           │
│                                                                                           │
│         ┌──────────────────────────────────────────────────────────────────────┐          │
│         │                                                                      │          │
│         ▼                                                                      │          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │          │
│  │                    API Server Client Certificate                          │   │          │
│  │                    (Distributed to ALL control planes)                     │   │          │
│  │                                                                           │   │          │
│  │  apiserver-etcd-client.pem                                               │   │          │
│  │  apiserver-etcd-client-key.pem                                           │   │          │
│  │                                                                           │   │          │
│  │  Used by: masterone, mastertwo, masterthree                              │   │          │
│  │  For: Client authentication to etcd cluster                               │   │          │
│  └─────────────────────────────────────────────────────────────────────────┘   │          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites {#prerequisites}

### Local Workstation Requirements

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Ubuntu/Debian | 20.04+ | Base OS |
| cfssl | Latest | Certificate generation |
| sshpass | Latest | Non-interactive SSH |

### Node Inventory

| Hostname | IP Address | Role |
|----------|------------|------|
| etcdone | 192.168.29.61 | etcd cluster member |
| etcdtwo | 192.168.29.62 | etcd cluster member |
| etcdthree | 192.168.29.63 | etcd cluster member |
| masterone | 192.168.29.51 | Control plane node 1 |
| mastertwo | 192.168.29.52 | Control plane node 2 |
| masterthree | 192.168.29.53 | Control plane node 3 |

---

## Certificate Generation {#certificate-generation}

### Step 1: Install CFSSL Tools

```bash
# Update package list and install cfssl
{
  sudo apt update
  sudo apt install -y golang-cfssl

  # Verify installation
  cfssl version
}
```

### Step 2: Create Certificate Authority (CA)

```bash
# Create CA configuration file
cat > ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "8760h"
        },
        "profiles": {
            "etcd": {
                "expiry": "8760h",
                "usages": ["signing","key encipherment","server auth","client auth"]
            }
        }
    }
}
EOF

# Create CA Certificate Signing Request (CSR)
cat > ca-csr.json <<EOF
{
  "CN": "etcd cluster",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "India",
      "O": "Kubernetes",
      "OU": "etcd-ca",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Generate CA certificate
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```

**Generated Files:**
```
ca.pem          # CA public certificate (distribute to ALL nodes)
ca-key.pem      # CA private key (KEEP SECURE, never distribute)
ca.csr          # Certificate signing request (can be discarded)
```

---

### Step 3: Generate etcd Node Certificates

```bash
# Set environment variables for etcd nodes
export ETCD1_IP=192.168.29.61
export ETCD1_NAME="etcdone"

export ETCD2_IP=192.168.29.62
export ETCD2_NAME="etcdtwo"

export ETCD3_IP=192.168.29.63
export ETCD3_NAME="etcdthree"

# Create CSR for etcdone
cat > etcdone-csr.json <<EOF
{
  "CN": "etcdone",
  "hosts": [
    "localhost",
    "127.0.0.1",
    "${ETCD1_IP}",
    "${ETCD1_NAME}"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "Jaipur",
      "O": "etcd",
      "OU": "etcd-cluster",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Create CSR for etcdtwo
cat > etcdtwo-csr.json <<EOF
{
  "CN": "etcdtwo",
  "hosts": [
    "localhost",
    "127.0.0.1",
    "${ETCD2_IP}",
    "${ETCD2_NAME}"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "Jaipur",
      "O": "etcd",
      "OU": "etcd-cluster",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Create CSR for etcdthree
cat > etcdthree-csr.json <<EOF
{
  "CN": "etcdthree",
  "hosts": [
    "localhost",
    "127.0.0.1",
    "${ETCD3_IP}",
    "${ETCD3_NAME}"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "IN",
      "L": "Jaipur",
      "O": "etcd",
      "OU": "etcd-cluster",
      "ST": "Rajasthan"
    }
  ]
}
EOF

# Generate certificates for each etcd node
cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=etcd \
  etcdone-csr.json | cfssljson -bare etcdone

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=etcd \
  etcdtwo-csr.json | cfssljson -bare etcdtwo

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=etcd \
  etcdthree-csr.json | cfssljson -bare etcdthree
```

**Generated Files per Node:**
```
etcdone.pem       # Public certificate for etcdone
etcdone-key.pem   # Private key for etcdone

etcdtwo.pem       # Public certificate for etcdtwo
etcdtwo-key.pem   # Private key for etcdtwo

etcdthree.pem     # Public certificate for etcdthree
etcdthree-key.pem # Private key for etcdthree
```

---

### Step 4: Generate API Server Client Certificate

This certificate will be used by **all three control plane nodes** to authenticate to the etcd cluster.

```bash
# Create client-specific CA config (client auth ONLY)
cat > ca-config-client.json <<EOF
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
  -config=ca-config-client.json \
  -profile=etcd \
  apiserver-etcd-client-csr.json | cfssljson -bare apiserver-etcd-client

# Verify certificate usage (should show ONLY client auth)
openssl x509 -in apiserver-etcd-client.pem -noout -text | grep -A2 "Extended Key Usage"
```

**Expected Output:**
```
Extended Key Usage:
    TLS Web Client Authentication
```

**Generated Files:**
```
apiserver-etcd-client.pem      # Client certificate (distribute to ALL masters)
apiserver-etcd-client-key.pem  # Client private key (distribute to ALL masters)
```

---

## 4. Certificate Distribution {#certificate-distribution}

### Step 1: Install sshpass

```bash
# Install sshpass for automated SSH
apt install -y sshpass
```

### Step 2: Copy Certificates to etcd Nodes

```bash
{
  PASSWORD="root"
  NODES=(etcdone etcdtwo etcdthree)

  # Create PKI directory on all etcd nodes
  for node in "${NODES[@]}"; do
    echo "Creating PKI directory on $node..."
    sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@"$node" "
      mkdir -p /etc/etcd/pki &&
      chown -R root:root /etc/etcd/pki &&
      chmod 700 /etc/etcd/pki
    "
  done

  # Copy certificates and set permissions for each node
  for node in "${NODES[@]}"; do
    echo "Copying certificates to $node..."
    
    sshpass -p "$PASSWORD" scp -o StrictHostKeyChecking=no \
      ca.pem \
      ${node}.pem \
      ${node}-key.pem \
      root@${node}:/etc/etcd/pki/

    sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@"$node" "
      chmod 600 /etc/etcd/pki/${node}-key.pem &&
      chmod 644 /etc/etcd/pki/${node}.pem &&
      chmod 644 /etc/etcd/pki/ca.pem
    "
    
    echo "✓ $node certificates configured"
  done
}
```

### Step 3: Copy Certificates to ALL Control Plane Nodes

**Key Difference from Phase 1:** Client certificates are distributed to **three** control plane nodes instead of just one.

```bash
{
  PASSWORD="root"

  # List ALL control-plane nodes
  MASTERS=(masterone mastertwo masterthree)

  for master in "${MASTERS[@]}"; do
    echo ">> Copying etcd client certs to $master"

    # Create directory
    sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@"$master" \
      "mkdir -p /etc/kubernetes/pki/etcd"

    # Copy certificates
    sshpass -p "$PASSWORD" scp -o StrictHostKeyChecking=no \
      ca.pem \
      apiserver-etcd-client.pem \
      apiserver-etcd-client-key.pem \
      root@"$master":/etc/kubernetes/pki/etcd/

    # Set permissions
    sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no root@"$master" "
      chmod 644 /etc/kubernetes/pki/etcd/ca.pem &&
      chmod 644 /etc/kubernetes/pki/etcd/apiserver-etcd-client.pem &&
      chmod 600 /etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem
    "
    
    echo "✓ $master certificates configured"
  done
}
```

**Expected Output:**
```
>> Copying etcd client certs to masterone
✓ masterone certificates configured
>> Copying etcd client certs to mastertwo
✓ mastertwo certificates configured
>> Copying etcd client certs to masterthree
✓ masterthree certificates configured
```

---

## 5. etcd Cluster Setup {#etcd-cluster-setup}

The etcd cluster setup remains the same as Phase 1. Run these commands on each etcd node.

### Install etcd Binaries (All etcd Nodes)

```bash
# Download and install etcd
{
  ETCD_VER=v3.5.21
  wget -q --show-progress "https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz"
  tar -zxf etcd-${ETCD_VER}-linux-amd64.tar.gz
  mv etcd-${ETCD_VER}-linux-amd64/etcd* /usr/local/bin/
  rm -rf etcd*
  etcdctl version
}
```

### Configure etcd on etcdone

```bash
{
  export ETCD1_IP=192.168.29.61
  export ETCD1_NAME="etcdone"
  export ETCD2_IP=192.168.29.62
  export ETCD2_NAME="etcdtwo"
  export ETCD3_IP=192.168.29.63
  export ETCD3_NAME="etcdthree"
  
  export ETCD_NODE_NAME=$(hostname -s)

  mkdir -p /var/lib/etcd/
  mkdir -p /etc/systemd/system/

  sudo cat <<EOF >/etc/systemd/system/etcd.service
[Unit]
Description=etcd
[Service]
Type=exec
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcdone.pem \\
  --key-file=/etc/etcd/pki/etcdone-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcdone.pem \\
  --peer-key-file=/etc/etcd/pki/etcdone-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth \\
  --client-cert-auth \\
  --initial-advertise-peer-urls https://${ETCD1_NAME}:2380 \\
  --listen-peer-urls https://${ETCD1_IP}:2380 \\
  --listen-client-urls https://${ETCD1_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD1_NAME}:2379 \\
  --initial-cluster-token etcd-cluster \\
  --initial-cluster etcdone=https://${ETCD1_NAME}:2380,etcdtwo=https://${ETCD2_NAME}:2380,etcdthree=https://${ETCD3_NAME}:2380 \\
  --initial-cluster-state new 

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

  systemctl daemon-reload
  systemctl enable --now etcd
}
```

### Configure etcd on etcdtwo

```bash
{
  export ETCD1_IP=192.168.29.61
  export ETCD1_NAME="etcdone"
  export ETCD2_IP=192.168.29.62
  export ETCD2_NAME="etcdtwo"
  export ETCD3_IP=192.168.29.63
  export ETCD3_NAME="etcdthree"
  
  export ETCD_NODE_NAME=$(hostname -s)

  mkdir -p /var/lib/etcd/

  sudo cat <<EOF >/etc/systemd/system/etcd.service
[Unit]
Description=etcd
[Service]
Type=exec
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcdtwo.pem \\
  --key-file=/etc/etcd/pki/etcdtwo-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcdtwo.pem \\
  --peer-key-file=/etc/etcd/pki/etcdtwo-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth \\
  --client-cert-auth \\
  --initial-advertise-peer-urls https://${ETCD2_NAME}:2380 \\
  --listen-peer-urls https://${ETCD2_IP}:2380 \\
  --listen-client-urls https://${ETCD2_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD2_NAME}:2379 \\
  --initial-cluster-token etcd-cluster \\
  --initial-cluster etcdone=https://${ETCD1_NAME}:2380,etcdtwo=https://${ETCD2_NAME}:2380,etcdthree=https://${ETCD3_NAME}:2380 \\
  --initial-cluster-state new

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

  systemctl daemon-reload
  systemctl enable --now etcd
}
```

### Configure etcd on etcdthree

```bash
{
  export ETCD1_IP=192.168.29.61
  export ETCD1_NAME="etcdone"
  export ETCD2_IP=192.168.29.62
  export ETCD2_NAME="etcdtwo"
  export ETCD3_IP=192.168.29.63
  export ETCD3_NAME="etcdthree"
  
  export ETCD_NODE_NAME=$(hostname -s)

  mkdir -p /var/lib/etcd/

  sudo cat <<EOF >/etc/systemd/system/etcd.service
[Unit]
Description=etcd
[Service]
Type=exec
ExecStart=/usr/local/bin/etcd \\
  --name ${ETCD_NODE_NAME} --data-dir=/var/lib/etcd \\
  --cert-file=/etc/etcd/pki/etcdthree.pem \\
  --key-file=/etc/etcd/pki/etcdthree-key.pem \\
  --peer-cert-file=/etc/etcd/pki/etcdthree.pem \\
  --peer-key-file=/etc/etcd/pki/etcdthree-key.pem \\
  --trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-trusted-ca-file=/etc/etcd/pki/ca.pem \\
  --peer-client-cert-auth \\
  --client-cert-auth \\
  --initial-advertise-peer-urls https://${ETCD3_NAME}:2380 \\
  --listen-peer-urls https://${ETCD3_IP}:2380 \\
  --listen-client-urls https://${ETCD3_IP}:2379,https://127.0.0.1:2379 \\
  --advertise-client-urls https://${ETCD3_NAME}:2379 \\
  --initial-cluster-token etcd-cluster \\
  --initial-cluster etcdone=https://${ETCD1_NAME}:2380,etcdtwo=https://${ETCD2_NAME}:2380,etcdthree=https://${ETCD3_NAME}:2380 \\
  --initial-cluster-state new

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

  systemctl daemon-reload
  systemctl enable --now etcd
}
```

---

## 6. Verification {#verification}

### On All etcd Nodes

```bash
# Set environment variables
export ENDPOINTS=https://etcdone:2379,https://etcdtwo:2379,https://etcdthree:2379
export ETCDCTL_CACERT=/etc/etcd/pki/ca.pem
```

### On etcdone

```bash
export ETCDCTL_CERT=/etc/etcd/pki/etcdone.pem
export ETCDCTL_KEY=/etc/etcd/pki/etcdone-key.pem

etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table
etcdctl --endpoints=$ENDPOINTS endpoint health --write-out=table
```

### On etcdtwo

```bash
export ETCDCTL_CERT=/etc/etcd/pki/etcdtwo.pem
export ETCDCTL_KEY=/etc/etcd/pki/etcdtwo-key.pem

etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table
etcdctl --endpoints=$ENDPOINTS endpoint health --write-out=table
```

### On etcdthree

```bash
export ETCDCTL_CERT=/etc/etcd/pki/etcdthree.pem
export ETCDCTL_KEY=/etc/etcd/pki/etcdthree-key.pem

etcdctl --endpoints=$ENDPOINTS endpoint status --write-out=table
etcdctl --endpoints=$ENDPOINTS endpoint health --write-out=table
```

### Verify Certificates on Control Plane Nodes

```bash
# On masterone, mastertwo, masterthree
ls -la /etc/kubernetes/pki/etcd/

# Expected output:
# ca.pem
# apiserver-etcd-client.pem
# apiserver-etcd-client-key.pem
```

