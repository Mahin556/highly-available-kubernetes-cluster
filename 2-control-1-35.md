# Kubernetes Control Plane Setup with External etcd Cluster

## Complete Integration Guide

This guide covers setting up a Kubernetes control plane that connects to an external highly-available etcd cluster.

---

## Table of Contents
1. [Architecture Overview](#k8s-architecture)
2. [Prerequisites](#k8s-prerequisites)
3. [Node Preparation](#node-preparation)
4. [Container Runtime Setup](#container-runtime)
5. [Kubernetes Installation](#kubernetes-installation)
6. [Cluster Initialization](#cluster-init)
7. [CNI Installation](#cni-setup)
8. [Worker Node Joining](#worker-join)
9. [Verification](#k8s-verification)

---

## 1. Architecture Overview {#k8s-architecture}

### Complete Cluster Topology

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster with External etcd                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │                        Control Plane Layer                            │    │
│   │  ┌─────────────────────────────────────────────────────────────┐    │    │
│   │  │  Master Node (192.168.29.51)                                 │    │    │
│   │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │    │    │
│   │  │  │ API Server  │  │ Controller  │  │  Scheduler  │          │    │    │
│   │  │  │   :6443     │  │   Manager   │  │             │          │    │    │
│   │  │  └──────┬──────┘  └─────────────┘  └─────────────┘          │    │    │
│   │  │         │                                                     │    │    │
│   │  │         │ TLS Client Certificates                             │    │    │
│   │  │         ▼                                                     │    │    │
│   │  │  ┌─────────────────────────────────────────────────┐         │    │    │
│   │  │  │              etcd Client Config                  │         │    │    │
│   │  │  │  ca.pem | apiserver-etcd-client.pem | key.pem   │         │    │    │
│   │  │  └─────────────────────────────────────────────────┘         │    │    │
│   │  └─────────────────────────────────────────────────────────────┘    │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                        │
│                                      │ HTTPS :2379                            │
│                                      ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │                        External etcd Cluster                          │    │
│   │                                                                       │    │
│   │   ┌────────────┐      ┌────────────┐      ┌────────────┐            │    │
│   │   │  ETCD-1    │◄────►│  ETCD-2    │◄────►│  ETCD-3    │            │    │
│   │   │  .61:2379  │      │  .62:2379  │      │  .63:2379  │            │    │
│   │   └────────────┘      └────────────┘      └────────────┘            │    │
│   │         ▲                    ▲                    ▲                   │    │
│   │         └────────────────────┴────────────────────┘                   │    │
│   │                   Peer Communication :2380                            │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │                         Worker Nodes                                  │    │
│   │   ┌────────────┐      ┌────────────┐      ┌────────────┐            │    │
│   │   │  Worker-1  │      │  Worker-2  │      │  Worker-N  │            │    │
│   │   │ kubelet    │      │ kubelet    │      │ kubelet    │            │    │
│   │   │ CRI-O      │      │ CRI-O      │      │ CRI-O      │            │    │
│   │   └────────────┘      └────────────┘      └────────────┘            │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │                     Network Layer (Calico CNI)                        │    │
│   │                                                                       │    │
│   │   Pod Network: 192.168.0.0/16                                        │    │
│   │   Service Network: 10.96.0.0/16                                      │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Component Communication Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Data Flow Diagram                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   1. kubectl ──────► API Server (6443)                                  │
│                           │                                              │
│   2. API Server ────────► etcd Cluster (2379)                           │
│         │                 (Read/Write cluster state)                     │
│         │                                                                │
│   3. API Server ◄─────── Scheduler                                       │
│         │                 (Pod placement decisions)                       │
│         │                                                                │
│   4. API Server ◄─────── Controller Manager                              │
│         │                 (Reconciliation loops)                          │
│         │                                                                │
│   5. API Server ────────► kubelet (10250)                                │
│                           (Pod specifications)                            │
│                           │                                              │
│   6. kubelet ◄──────────► CRI-O (Container Runtime)                      │
│                           (Container lifecycle)                           │
│                           │                                              │
│   7. CRI-O ─────────────► Containers                                     │
│                                                                          │
│   8. kube-proxy ────────► iptables/ipvs                                  │
│                           (Service networking)                            │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Prerequisites {#k8s-prerequisites}

### Node Specifications

| Node Type | Hostname | IP Address | CPU | RAM | Disk |
|-----------|----------|------------|-----|-----|------|
| Master | masterone | 192.168.29.51 | 2+ cores | 4+ GB | 40+ GB |
| Worker | workerone | 192.168.29.52 | 2+ cores | 4+ GB | 40+ GB |
| etcd-1 | etcdone | 192.168.29.61 | 2+ cores | 4+ GB | 40+ GB SSD |
| etcd-2 | etcdtwo | 192.168.29.62 | 2+ cores | 4+ GB | 40+ GB SSD |
| etcd-3 | etcdthree | 192.168.29.63 | 2+ cores | 4+ GB | 40+ GB SSD |

### Network Requirements

| Component | Port | Protocol | Source | Destination |
|-----------|------|----------|--------|-------------|
| API Server | 6443 | TCP | All | Master Node |
| etcd Client | 2379 | TCP | Master Node | etcd Nodes |
| etcd Peer | 2380 | TCP | etcd Nodes | etcd Nodes |
| kubelet | 10250 | TCP | Master Node | Worker Nodes |
| NodePort Services | 30000-32767 | TCP | All | All Nodes |
| Calico BGP | 179 | TCP | All Nodes | All Nodes |
| Calico VXLAN | 4789 | UDP | All Nodes | All Nodes |

---

## 3. Node Preparation {#node-preparation}

### System Requirements (All Nodes)

#### Disable Swap
Kubernetes requires swap to be disabled for proper resource management and pod scheduling.

```bash
# Disable swap immediately
sudo swapoff -a

# Permanently disable swap in fstab
sudo sed -e '/swap/s/^/#/g' -i /etc/fstab

# Verify swap is disabled
free -h
# Swap line should show 0
```

**Why Disable Swap?**
- Kubernetes scheduler assumes memory is dedicated to pods
- Swap would allow pods to exceed memory limits
- Performance degradation when swapping occurs
- Memory accounting becomes inaccurate

#### Configure Kernel Modules
These modules are required for container networking and overlay filesystems.

```bash
# Create modules configuration
sudo tee /etc/modules-load.d/modules.conf <<EOF
overlay
br_netfilter
EOF

# Load modules immediately
sudo modprobe overlay
sudo modprobe br_netfilter

# Verify modules are loaded
lsmod | grep overlay
lsmod | grep br_netfilter
```

**Module Explanations:**

| Module | Purpose |
|--------|---------|
| `overlay` | OverlayFS - allows multiple filesystem layers (used by container images) |
| `br_netfilter` | Bridge netfilter - enables iptables to filter bridged traffic (required for pod-to-pod communication) |

#### Configure Kernel Parameters
```bash
# Create sysctl configuration
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Apply sysctl settings
sudo sysctl --system

# Verify settings
sysctl net.bridge.bridge-nf-call-iptables
# Should output: net.bridge.bridge-nf-call-iptables = 1
```

**Parameter Explanations:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `bridge-nf-call-iptables` | 1 | Allow iptables to process bridged traffic (pod networking) |
| `bridge-nf-call-ip6tables` | 1 | Same for IPv6 |
| `ip_forward` | 1 | Enable IP forwarding (pod-to-pod routing) |

#### Configure Hostname and Hosts File
```bash
# On Master Node
sudo hostnamectl set-hostname masterone

# On Worker Nodes
sudo hostnamectl set-hostname workerone

# Update /etc/hosts on all nodes
sudo tee -a /etc/hosts <<EOF
192.168.29.51 masterone
192.168.29.52 workerone
192.168.29.61 etcdone
192.168.29.62 etcdtwo
192.168.29.63 etcdthree
EOF
```

---

## 4. Container Runtime Setup (CRI-O) {#container-runtime}

### What is CRI-O?
CRI-O is a lightweight container runtime specifically designed for Kubernetes. It implements the Kubernetes Container Runtime Interface (CRI).

### Installation (All Nodes)

#### Set Version Variables
```bash
# Kubernetes and CRI-O version alignment
KUBERNETES_VERSION=v1.35
CRIO_VERSION=v1.35
```

**Version Compatibility Matrix:**
| Kubernetes | CRI-O | Status |
|------------|-------|--------|
| v1.35 | v1.35 | ✓ Compatible |
| v1.34 | v1.34 | ✓ Compatible |
| v1.33 | v1.33 | ✓ Compatible |

#### Add Repositories
```bash
# Update package list
sudo apt-get update -y
sudo apt-get install -y software-properties-common curl gnupg

# Create keyring directory
sudo mkdir -p /etc/apt/keyrings

# Add Kubernetes repository
curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key |
    sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" |
    sudo tee /etc/apt/sources.list.d/kubernetes.list

# Add CRI-O repository
curl -fsSL https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key |
    sudo gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/ /" |
    sudo tee /etc/apt/sources.list.d/cri-o.list
```

#### Install Packages
```bash
# Update package list with new repositories
sudo apt-get update -y

# Install CRI-O, Kubernetes tools
sudo apt-get install -y cri-o cri-tools kubelet kubeadm kubectl

# Hold packages to prevent accidental upgrades
sudo apt-mark hold kubelet kubeadm kubectl cri-o
```

**Package Descriptions:**

| Package | Purpose |
|---------|---------|
| `cri-o` | Container runtime that implements CRI |
| `cri-tools` | CLI tools (crictl) for CRI operations |
| `kubelet` | Node agent that manages pods |
| `kubeadm` | Tool for bootstrapping Kubernetes clusters |
| `kubectl` | CLI for interacting with Kubernetes API |

#### Start CRI-O Service
```bash
# Enable and start CRI-O
sudo systemctl enable --now crio.service

# Verify CRI-O is running
sudo systemctl status crio.service

# Check CRI-O version
crio --version

# Test CRI-O with crictl
sudo crictl version
```

**Expected Output:**
```
Version:  0.1.0
RuntimeName:  cri-o
RuntimeVersion:  1.35.0
RuntimeApiVersion:  v1
```

#### Configure CRI-O (Optional)
```bash
# View current configuration
sudo crio config

# Common configurations in /etc/crio/crio.conf
# - Pause image
# - CNI configuration directory
# - Storage driver (overlay)
```

---

## 5. Kubernetes Installation Verification {#kubernetes-installation}

### Verify Component Versions

```bash
# Check kubeadm version
kubeadm version
# Output: kubeadm version: &version.Info{Major:"1", Minor:"35", ...}

# Check kubelet version
kubelet --version
# Output: Kubernetes v1.35.0

# Check kubectl version
kubectl version --client
# Output: Client Version: v1.35.0

# Check crictl version
crictl --version
# Output: crictl version v1.35.0
```

### Enable kubelet Service
```bash
# kubelet is installed but not started yet
# It will be started after kubeadm init/join
sudo systemctl enable kubelet.service

# Note: kubelet will be in a crash loop until cluster is initialized
# This is normal behavior
sudo systemctl status kubelet
```

---

## 6. Cluster Initialization {#cluster-init}

### Step 1: Verify etcd Cluster is Ready

**On Master Node:**
```bash
# Test connectivity to etcd cluster
curl -k https://192.168.29.61:2379/version
curl -k https://192.168.29.62:2379/version
curl -k https://192.168.29.63:2379/version

# With certificates (more accurate test)
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.pem
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/apiserver-etcd-client.pem
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem

etcdctl --endpoints=https://192.168.29.61:2379,https://192.168.29.62:2379,https://192.168.29.63:2379 \
  endpoint health
```

**Expected Output:**
```
https://192.168.29.61:2379 is healthy: successfully committed proposal: took = 2.5ms
https://192.168.29.62:2379 is healthy: successfully committed proposal: took = 3.1ms
https://192.168.29.63:2379 is healthy: successfully committed proposal: took = 2.8ms
```

### Step 2: Set Environment Variables
```bash
# etcd cluster endpoints
export ETCD1_IP=192.168.29.61
export ETCD2_IP=192.168.29.62
export ETCD3_IP=192.168.29.63

# Master node IP
export MASTER_IP=192.168.29.51
```

### Step 3: Create kubeadm Configuration

```bash
cat <<EOF > kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration

clusterName: kubernetes
kubernetesVersion: v1.35.0

# Networking configuration
networking:
  podSubnet: "192.168.0.0/16"      # Calico default pod network
  serviceSubnet: "10.96.0.0/16"    # Service cluster IP range
  dnsDomain: "cluster.local"

# API Server configuration
apiServer:
  extraArgs:
    enable-admission-plugins: NodeRestriction
    audit-log-path: /var/log/kubernetes/audit.log
  certSANs:
    - localhost
    - 127.0.0.1
    - ${MASTER_IP}

# Controller Manager configuration
controllerManager:
  extraArgs:
    cluster-signing-cert-file: /etc/kubernetes/pki/ca.crt
    cluster-signing-key-file: /etc/kubernetes/pki/ca.key

# External ETCD configuration
etcd:
  external:
    endpoints:
      - https://${ETCD1_IP}:2379
      - https://${ETCD2_IP}:2379
      - https://${ETCD3_IP}:2379
    caFile: /etc/kubernetes/pki/etcd/ca.pem
    certFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client.pem
    keyFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration

localAPIEndpoint:
  advertiseAddress: "${MASTER_IP}"
  bindPort: 6443

# Bootstrap token configuration
bootstrapTokens:
  - groups:
      - system:bootstrappers:kubeadm:default-node-token
    token: abcdef.0123456789abcdef
    ttl: 24h0m0s
    usages:
      - signing
      - authentication

# Certificate key for uploading certificates (when adding control plane nodes)
certificateKey: ""
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

# Performance optimizations
serializeImagePulls: false
maxParallelImagePulls: 10

# Resource constraints
evictionHard:
  memory.available: "200Mi"
  nodefs.available: "20%"
  nodefs.inodesFree: "5%"
  imagefs.available: "15%"

# Container runtime endpoint
containerRuntimeEndpoint: "unix:///var/run/crio/crio.sock"
EOF
```

**Configuration Breakdown:**

| Section | Purpose |
|---------|---------|
| `ClusterConfiguration` | Global cluster settings |
| `networking` | Pod and service CIDR ranges |
| `etcd.external` | Connection details for external etcd |
| `InitConfiguration` | Bootstrap settings for first control plane node |
| `KubeletConfiguration` | Node agent configuration |

### Step 4: Pull Container Images
```bash
# Pull all required container images
sudo kubeadm config images pull

# List pulled images
sudo crictl images
```

**Images Pulled:**
```
k8s.gcr.io/kube-apiserver:v1.35.0
k8s.gcr.io/kube-controller-manager:v1.35.0
k8s.gcr.io/kube-scheduler:v1.35.0
k8s.gcr.io/kube-proxy:v1.35.0
k8s.gcr.io/pause:3.10
k8s.gcr.io/etcd:3.5.21-0
k8s.gcr.io/coredns/coredns:v1.12.0
```

### Step 5: Initialize Control Plane
```bash
# Initialize the cluster
sudo kubeadm init --config kubeadm-config.yaml --upload-certs --ignore-preflight-errors=all

# Wait for completion
sleep 20
```

**Expected Output:**
```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You can now join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.29.51:6443 --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>
```

### Step 6: Configure kubectl Access
```bash
# Create .kube directory
mkdir -p $HOME/.kube

# Copy admin configuration
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Set proper ownership
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify access
kubectl cluster-info
```

**Expected Output:**
```
Kubernetes control plane is running at https://192.168.29.51:6443
CoreDNS is running at https://192.168.29.51:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

### Cluster Reset (If Needed)
```bash
# If initialization fails, reset and try again
sudo kubeadm reset -f

# Clean up directories
sudo rm -rf /etc/kubernetes /var/lib/etcd /var/lib/kubelet

# Restart services
sudo systemctl restart crio
sudo systemctl restart kubelet

# Remove .kube config
rm -rf $HOME/.kube
```

---

## 7. CNI Installation (Calico) {#cni-setup}

### What is CNI?
Container Network Interface (CNI) provides networking for pods. Calico is a popular CNI that offers:
- Pod-to-pod networking
- Network policy enforcement
- BGP routing or VXLAN overlay

### Install Calico
```bash
# Download and apply Calico manifests
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/calico.yaml

# Wait for Calico pods to start
kubectl -n kube-system wait --for=condition=ready pod -l k8s-app=calico-node --timeout=300s
```

### Verify Calico Installation
```bash
# Check Calico pods
kubectl get pods -n kube-system -l k8s-app=calico-node

# Check Calico DaemonSet
kubectl get ds -n kube-system calico-node

# View Calico logs
kubectl logs -n kube-system -l k8s-app=calico-node --tail=20
```

**Expected Output:**
```
NAME                READY   STATUS    RESTARTS   AGE
calico-node-xxxxx   1/1     Running   0          2m
```

### Network Architecture with Calico

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Calico Networking                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   Pod Network: 192.168.0.0/16                                           │
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  Node 1 (192.168.29.51)                                          │   │
│   │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │   │
│   │  │ Pod A       │    │ Pod B       │    │ Pod C       │          │   │
│   │  │ 192.168.1.2 │    │ 192.168.1.3 │    │ 192.168.1.4 │          │   │
│   │  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘          │   │
│   │         │                  │                  │                   │   │
│   │         └──────────────────┼──────────────────┘                   │   │
│   │                            │                                      │   │
│   │                   ┌────────▼────────┐                            │   │
│   │                   │   calico0       │                            │   │
│   │                   │   (VXLAN/BGP)   │                            │   │
│   │                   └────────┬────────┘                            │   │
│   └────────────────────────────┼─────────────────────────────────────┘   │
│                                │                                          │
│                                │ VXLAN Tunnel / BGP Route                  │
│                                │                                          │
│   ┌────────────────────────────┼─────────────────────────────────────┐   │
│   │  Node 2 (192.168.29.52)    │                                      │   │
│   │                   ┌────────▼────────┐                            │   │
│   │                   │   calico0       │                            │   │
│   │                   └────────┬────────┘                            │   │
│   │                            │                                      │   │
│   │         ┌──────────────────┼──────────────────┐                   │   │
│   │         │                  │                  │                   │   │
│   │  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐          │   │
│   │  │ Pod D       │    │ Pod E       │    │ Pod F       │          │   │
│   │  │ 192.168.2.2 │    │ 192.168.2.3 │    │ 192.168.2.4 │          │   │
│   │  └─────────────┘    └─────────────┘    └─────────────┘          │   │
│   └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Worker Node Joining {#worker-join}

### On Each Worker Node

#### Prerequisites Check
Ensure the following steps are completed on each worker node:
- [x] Node preparation (swap, modules, sysctl)
- [x] CRI-O installation
- [x] Kubernetes packages installation

#### Generate Join Command (on Master)
```bash
# Create a new token for worker nodes
kubeadm token create --print-join-command
```

**Output Example:**
```
kubeadm join 192.168.29.51:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef
```

#### Join Worker Node
```bash
# Run the join command on each worker node as root
sudo kubeadm join 192.168.29.51:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef
```

**Expected Output:**
```
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

### Token Management

| Command | Purpose |
|---------|---------|
| `kubeadm token list` | List all active tokens |
| `kubeadm token create` | Create a new token |
| `kubeadm token delete <token>` | Delete a token |
| `kubeadm token create --print-join-command` | Generate full join command |

---

## 9. Verification {#k8s-verification}

### Check Cluster Status

#### Node Status
```bash
# List all nodes
kubectl get nodes

# Detailed node information
kubectl get nodes -o wide

# Check node conditions
kubectl describe nodes
```

**Expected Output:**
```
NAME         STATUS   ROLES           AGE   VERSION
masterone    Ready    control-plane   10m   v1.35.0
workerone    Ready    <none>          5m    v1.35.0
workertwo    Ready    <none>          3m    v1.35.0
```

#### Pod Status
```bash
# All pods in all namespaces
kubectl get pods --all-namespaces

# Watch pod status (Ctrl+C to exit)
kubectl get pods --all-namespaces -w
```

**Expected Output:**
```
NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   calico-kube-controllers-xxx                1/1     Running   0          8m
kube-system   calico-node-xxxxx                          1/1     Running   0          8m
kube-system   calico-node-yyyyy                          1/1     Running   0          5m
kube-system   calico-node-zzzzz                          1/1     Running   0          3m
kube-system   coredns-xxx                                1/1     Running   0          10m
kube-system   coredns-yyy                                1/1     Running   0          10m
kube-system   kube-apiserver-masterone                   1/1     Running   0          10m
kube-system   kube-controller-manager-masterone          1/1     Running   0          10m
kube-system   kube-proxy-xxxxx                           1/1     Running   0          10m
kube-system   kube-proxy-yyyyy                           1/1     Running   0          5m
kube-system   kube-proxy-zzzzz                           1/1     Running   0          3m
kube-system   kube-scheduler-masterone                   1/1     Running   0          10m
```

### Test Cluster Functionality

#### Deploy Test Application
```bash
# Create a test deployment
kubectl create deployment nginx --image=nginx:alpine

# Expose the deployment
kubectl expose deployment nginx --port=80 --type=NodePort

# Check deployment
kubectl get deployments
kubectl get pods
kubectl get services
```

**Output:**
```
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
nginx    1/1     1            1           30s

NAME                      READY   STATUS    RESTARTS   AGE
nginx-xxxxxxxxxx-xxxxx    1/1     Running   0          30s

NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        15m
nginx        NodePort    10.96.123.456   <none>        80:30080/TCP   30s
```

#### Test Application Access
```bash
# Get node IP and port
NODE_PORT=$(kubectl get service nginx -o jsonpath='{.spec.ports[0].nodePort}')
echo "Access nginx at: http://192.168.29.52:${NODE_PORT}"

# Test with curl
curl http://192.168.29.52:${NODE_PORT}
```

### Verify etcd Integration

#### Check etcd Data from Kubernetes
```bash
# On Master Node
# List all Kubernetes resources stored in etcd
kubectl get all --all-namespaces

# Check specific etcd keys
etcdctl --endpoints=https://192.168.29.61:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.pem \
  --cert=/etc/kubernetes/pki/etcd/apiserver-etcd-client.pem \
  --key=/etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem \
  get / --prefix --keys-only | head -20
```

**Expected Output (etcd keys):**
```
/registry/apiregistration.k8s.io/apiservices/v1.
/registry/apiregistration.k8s.io/apiservices/v1.apps
/registry/apiregistration.k8s.io/apiservices/v1.authentication.k8s.io
/registry/apiregistration.k8s.io/apiservices/v1.authorization.k8s.io
/registry/apiregistration.k8s.io/apiservices/v1.autoscaling
...
```

#### On etcd Nodes: Verify Kubernetes Data
```bash
# On any etcd node
unset ETCDCTL_ENDPOINTS
export ETCDCTL_CACERT=/etc/etcd/pki/ca.pem
export ETCDCTL_CERT=/etc/etcd/pki/etcd.pem
export ETCDCTL_KEY=/etc/etcd/pki/etcd-key.pem

# Check Kubernetes-specific keys
etcdctl get /registry/namespaces --prefix --keys-only | head -10

# Count total Kubernetes objects stored
etcdctl get / --prefix --keys-only | grep "^/registry/" | wc -l
```

### High Availability Testing

#### Test etcd Failure Impact
```bash
# 1. Check cluster status
kubectl get nodes
kubectl get pods --all-namespaces

# 2. Stop one etcd node
ssh root@192.168.29.62 "systemctl stop etcd"

# 3. Verify cluster still works (quorum maintained)
kubectl create deployment test-ha --image=nginx:alpine
kubectl get pods

# 4. Restart etcd node
ssh root@192.168.29.62 "systemctl start etcd"

# 5. Clean up
kubectl delete deployment test-ha
```

---

## Summary: Complete Setup Checklist

### Pre-Installation (All Nodes)
- [ ] Disable swap
- [ ] Load kernel modules (overlay, br_netfilter)
- [ ] Configure sysctl parameters
- [ ] Set hostname and update /etc/hosts
- [ ] Install CRI-O
- [ ] Install kubelet, kubeadm, kubectl

### etcd Nodes
- [ ] Install etcd binaries
- [ ] Configure certificates
- [ ] Create systemd service
- [ ] Start and verify etcd cluster

### Master Node
- [ ] Copy etcd client certificates
- [ ] Create kubeadm-config.yaml
- [ ] Run kubeadm init
- [ ] Configure kubectl
- [ ] Install Calico CNI

### Worker Nodes
- [ ] Run kubeadm join command
- [ ] Verify node joins cluster

### Post-Installation Verification
- [ ] All nodes show Ready status
- [ ] All system pods running
- [ ] Deploy test application successfully
- [ ] etcd cluster healthy
- [ ] Data replication working between etcd nodes

---

## Troubleshooting Quick Reference

| Issue | Command | Solution |
|-------|---------|----------|
| Nodes not ready | `kubectl describe node <node>` | Check kubelet logs, CNI |
| Pods pending | `kubectl describe pod <pod>` | Check node resources, tolerations |
| etcd connection failed | `curl -k https://etcd-ip:2379/version` | Verify certificates, network |
| kubelet not starting | `journalctl -u kubelet -f` | Check config, CRI runtime |
| Calico issues | `kubectl logs -n kube-system calico-node-xxx` | Check BGP/VXLAN config |