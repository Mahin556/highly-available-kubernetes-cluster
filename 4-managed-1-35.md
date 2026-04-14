# Multi-Master Control Plane with Dual Load Balancers

## Complete Guide for HA Kubernetes Control Plane with Keepalived VIP

This guide covers the initialization of the first control plane node and joining additional control plane nodes in a fully HA architecture with dual load balancers and Keepalived VIP.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Node Preparation](#node-preparation)
3. [First Control Plane Initialization](#first-control-plane)
4. [Understanding the Configuration](#understanding-configuration)
5. [Joining Additional Control Planes](#joining-control-planes)
6. [kubectl Configuration](#kubectl-configuration)
7. [CNI Installation](#cni-installation)
8. [Verification](#verification)
9. [Worker Node Joining](#worker-node-joining)

---

## Architecture Overview {#architecture-overview}

### Phase 3 Complete Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 3: FULL HA KUBERNETES CLUSTER                                  │
│               Dual Load Balancers + Keepalived VIP + 3 Control Planes                   │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         External etcd Cluster (HA Data Layer)                   │   │
│   │   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                       │   │
│   │   │   etcdone   │◄───►│   etcdtwo   │◄───►│  etcdthree  │  Raft Consensus       │   │
│   │   │   .61:2379  │     │   .62:2379  │     │   .63:2379  │                       │   │
│   │   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘                       │   │
│   │          └───────────────────┼───────────────────┘                              │   │
│   │                              │ HTTPS :2379                                      │   │
│   └──────────────────────────────┼──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│                                  ▼                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    Virtual IP (VIP) - Keepalived                                │   │
│   │                        192.168.29.100:6443                                      │   │
│   │                       (controlPlaneEndpoint)                                    │   │
│   └──────────────────────────────┬──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│            ┌─────────────────────┴─────────────────────┐                                │
│            │                                           │                                │
│            ▼                                           ▼                                │
│   ┌─────────────────────┐                   ┌─────────────────────┐                     │
│   │      lbone          │                   │      lbtwo          │                     │
│   │   (PRIMARY - .81)   │◄─────VRRP────────►│   (BACKUP - .82)    │                     │
│   │   Priority: 101     │                   │   Priority: 100     │                     │
│   └──────────┬──────────┘                   └──────────┬──────────┘                     │
│              │                                         │                                │
│              └──────────────────┬──────────────────────┘                                │
│                                 │                                                       │
│            ┌────────────────────┼────────────────────┐                                  │
│            │                    │                    │                                  │
│            ▼                    ▼                    ▼                                  │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                         │
│   │   masterone     │  │   mastertwo     │  │  masterthree    │                         │
│   │   .51:6443      │  │   .52:6443      │  │   .53:6443      │                         │
│   │   [INITIALIZED] │  │   [JOINED]      │  │   [JOINED]      │                         │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘                         │
│            │                    │                    │                                  │
│            └────────────────────┼────────────────────┘                                  │
│                                 │                                                       │
│                                 │ HTTPS :6443 (kubelet API)                             │
│                                 ▼                                                       │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Worker Nodes                                       │   │
│   │                    workerone (.71)  |  workertwo (.72)                          │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Node Preparation {#node-preparation}

Run these commands on **ALL control plane nodes** (masterone, mastertwo, masterthree).

### Step 1: Disable Swap

```bash
sudo swapoff -a
sudo sed -e '/swap/s/^/#/g' -i /etc/fstab
```

### Step 2: Load Kernel Modules

```bash
sudo tee /etc/modules-load.d/modules.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### Step 3: Configure Kernel Parameters

```bash
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

### Step 4: Set Versions and Install Packages

```bash
KUBERNETES_VERSION=v1.35
CRIO_VERSION=v1.35

# Install prerequisites
sudo apt-get update -y
sudo apt-get install -y software-properties-common curl gnupg

# Add Kubernetes repo
curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key |
    sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" |
    sudo tee /etc/apt/sources.list.d/kubernetes.list

# Add CRI-O repo
curl -fsSL https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key |
    sudo gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/ /" |
    sudo tee /etc/apt/sources.list.d/cri-o.list

# Install packages
sudo apt-get update -y
sudo apt-get install -y cri-o cri-tools kubelet kubeadm kubectl

# Hold packages
sudo apt-mark hold kubelet kubeadm kubectl cri-o

# Start CRI-O
sudo systemctl enable --now crio.service
```

### Step 5: Verify Installations

```bash
kubeadm version
kubelet --version
kubectl version --client
```

---

## First Control Plane Initialization {#first-control-plane}

Run these commands on **masterone** (192.168.29.51) only.

### Step 1: Create kubeadm Configuration

```bash
cat <<EOF > kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration

clusterName: kubernetes
kubernetesVersion: v1.35.0

# Load balancer / VIP (MANDATORY for HA)
controlPlaneEndpoint: "192.168.29.100:6443"

networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/16

# External etcd
etcd:
  external:
    endpoints:
      - https://etcdone:2379
      - https://etcdtwo:2379
      - https://etcdthree:2379
    caFile: /etc/kubernetes/pki/etcd/ca.pem
    certFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client.pem
    keyFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem

# API server certificate SANs (CRITICAL for HA with VIP)
apiServer:
  certSANs:
    - "192.168.29.81"           # lbone IP
    - "192.168.29.100"          # VIP (controlPlaneEndpoint)
    - "masterone"               # Node hostname
    - "192.168.29.51"           # Node IP
    - "127.0.0.1"               # Localhost
    - "kubernetes"
    - "kubernetes.default"
    - "kubernetes.default.svc"
    - "kubernetes.default.svc.cluster.local"

---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration

localAPIEndpoint:
  advertiseAddress: 192.168.29.51   # MASTERONE IP
  bindPort: 6443

nodeRegistration:
  name: masterone
  criSocket: unix:///var/run/crio/crio.sock

---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

serializeImagePulls: false
maxParallelImagePulls: 10

evictionHard:
  memory.available: "200Mi"
  nodefs.available: "20%"
  nodefs.inodesFree: "5%"
EOF
```

### Step 2: Pull Images and Initialize

```bash
# Pull required container images
sudo kubeadm config images pull
sleep 5

# Initialize the cluster
sudo kubeadm init --config kubeadm-config.yaml --upload-certs --ignore-preflight-errors=all
```

### Step 3: Key Output Values to Save

From the initialization output, save these critical values:

```
✅ controlPlaneEndpoint: 192.168.29.100:6443

✅ Join command for OTHER CONTROL PLANES:
kubeadm join 192.168.29.100:6443 --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c \
    --control-plane --certificate-key 15c75dbca6500dba3bd0bce5b20a46a6f97836da98925562f20711adf58442b6

✅ Join command for WORKER NODES:
kubeadm join 192.168.29.100:6443 --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c
```

| Value | Purpose | Expiry |
|-------|---------|--------|
| `--token` | Bootstrap authentication | 24 hours |
| `--discovery-token-ca-cert-hash` | CA hash for secure discovery | Permanent |
| `--certificate-key` | Decrypt control plane certs | **2 hours** |

---

## Understanding the Configuration {#understanding-configuration}

### Certificate SANs Verification

From the init output:
```
[certs] apiserver serving cert is signed for DNS names 
[kubernetes kubernetes.default kubernetes.default.svc 
 kubernetes.default.svc.cluster.local masterone] 
and IPs [10.96.0.1 192.168.29.51 192.168.29.100 192.168.29.81 127.0.0.1]
```

✅ **The VIP (192.168.29.100) is included in the certificate!**
✅ **The load balancer IP (192.168.29.81) is included!**

### Why This Matters

| Client | Connects To | Certificate Valid? |
|--------|-------------|-------------------|
| kubectl | VIP (192.168.29.100) | ✅ Yes (in SANs) |
| kubectl | lbone (192.168.29.81) | ✅ Yes (in SANs) |
| kubectl | masterone (192.168.29.51) | ✅ Yes (in SANs) |
| kubelet | VIP (192.168.29.100) | ✅ Yes (in SANs) |

---

## Joining Additional Control Planes {#joining-control-planes}

### ⚠️ IMPORTANT: The --apiserver-advertise-address Flag

When joining additional control plane nodes, you **MUST** specify the local IP address of the node you're joining:

```bash
--apiserver-advertise-address <LOCAL_IP_OF_THIS_NODE>
```

**Without this flag, the node may advertise the wrong IP!**

### Join mastertwo (192.168.29.52)

```bash
kubeadm join 192.168.29.100:6443 \
    --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c \
    --control-plane \
    --certificate-key 15c75dbca6500dba3bd0bce5b20a46a6f97836da98925562f20711adf58442b6 \
    --apiserver-advertise-address 192.168.29.52
```

### Join masterthree (192.168.29.53)

```bash
kubeadm join 192.168.29.100:6443 \
    --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c \
    --control-plane \
    --certificate-key 15c75dbca6500dba3bd0bce5b20a46a6f97836da98925562f20711adf58442b6 \
    --apiserver-advertise-address 192.168.29.53
```

### Join Command Breakdown

| Flag | Purpose | Example |
|------|---------|---------|
| `192.168.29.100:6443` | VIP endpoint (controlPlaneEndpoint) | Always use VIP |
| `--token` | Bootstrap token | From init output |
| `--discovery-token-ca-cert-hash` | CA certificate hash | From init output |
| `--control-plane` | Marks as control plane node | Required |
| `--certificate-key` | Decrypts control plane certs | From init output |
| `--apiserver-advertise-address` | **LOCAL IP of this node** | **CRITICAL!** |

### Join Process Output (masterthree example)

```
[download-certs] Downloading the certificates in Secret "kubeadm-certs"
[certs] apiserver serving cert is signed for DNS names [... masterone masterthree] 
        and IPs [10.96.0.1 192.168.29.53 192.168.29.81 192.168.29.51 127.0.0.1]

This node has joined the cluster and a new control plane instance was created:
* Certificate signing request was sent to apiserver and approval was received.
* The Kubelet was informed of the new secure connection details.
* Control plane label and taint were applied to the new node.
* The Kubernetes control plane instances scaled up.
```

---

## kubectl Configuration {#kubectl-configuration}

Run on **each control plane node**:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify access
kubectl cluster-info
kubectl get nodes
```

**Expected Output:**
```
Kubernetes control plane is running at https://192.168.29.100:6443

NAME           STATUS     ROLES           AGE   VERSION
masterone      NotReady   control-plane   5m    v1.35.0
mastertwo      NotReady   control-plane   2m    v1.35.0
masterthree    NotReady   control-plane   30s   v1.35.0
```

---

## CNI Installation {#cni-installation}

Run on **masterone**:

```bash
# Install Calico CNI
kubectl apply -f https://docs.tigera.io/calico/latest/manifests/calico.yaml

# Alternative (if above fails)
kubectl --kubeconfig=/etc/kubernetes/admin.conf create -f https://docs.projectcalico.org/v3.18/manifests/calico.yaml

# Wait for nodes to become Ready
kubectl get nodes -w
```

**Expected Output:**
```
NAME           STATUS   ROLES           AGE   VERSION
masterone      Ready    control-plane   8m    v1.35.0
mastertwo      Ready    control-plane   5m    v1.35.0
masterthree    Ready    control-plane   3m    v1.35.0
```

---

## Verification {#verification}

### Check Cluster Info

```bash
kubectl cluster-info
```

### Check All Nodes

```bash
kubectl get nodes -o wide
```

**Expected Output:**
```
NAME           STATUS   ROLES           AGE   VERSION   INTERNAL-IP
masterone      Ready    control-plane   10m   v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   7m    v1.35.0   192.168.29.52
masterthree    Ready    control-plane   5m    v1.35.0   192.168.29.53
```

### Check Control Plane Pods

```bash
kubectl get pods -n kube-system -o wide | grep -E "(apiserver|controller|scheduler)"
```

**Expected Output:**
```
kube-apiserver-masterone            1/1     Running   0   10m   192.168.29.51
kube-apiserver-mastertwo            1/1     Running   0   7m    192.168.29.52
kube-apiserver-masterthree          1/1     Running   0   5m    192.168.29.53
kube-controller-manager-masterone   1/1     Running   0   10m   192.168.29.51
kube-controller-manager-mastertwo   1/1     Running   0   7m    192.168.29.52
kube-controller-manager-masterthree 1/1     Running   0   5m    192.168.29.53
kube-scheduler-masterone            1/1     Running   0   10m   192.168.29.51
kube-scheduler-mastertwo            1/1     Running   0   7m    192.168.29.52
kube-scheduler-masterthree          1/1     Running   0   5m    192.168.29.53
```

### Test API Server Through VIP

```bash
# From any node
curl -k https://192.168.29.100:6443/livez
```

**Expected Output:** `ok`

---

## Worker Node Joining {#worker-node-joining}

### Generate Worker Join Command (if needed)

```bash
# On any control plane
kubeadm token create --print-join-command
```

### Join Worker Node

```bash
# On workerone (192.168.29.71)
kubeadm join 192.168.29.100:6443 \
    --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c
```

**Note:** Workers connect to the **VIP** (192.168.29.100), not directly to individual masters.

---

## Token Management

### Generate New Join Commands

```bash
# For control plane nodes
kubeadm token create --print-join-command --certificate-key \
$(kubeadm init phase upload-certs --upload-certs | tail -1)

# For worker nodes
kubeadm token create --print-join-command
```

### List Active Tokens

```bash
kubeadm token list
```

---

## Reset Procedures

### Reset a Control Plane Node

```bash
# On the node to reset
sudo kubeadm reset -f
sudo rm -rf /etc/kubernetes /var/lib/kubelet
sudo systemctl restart crio
sudo systemctl restart kubelet
```

### Remove Node from Cluster

```bash
# On a healthy control plane
kubectl delete node <node-name>
```

