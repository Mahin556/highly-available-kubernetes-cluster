# Worker Node Setup for Full HA Cluster

## Complete Worker Node Configuration with Dual Load Balancers

This guide covers the setup and configuration of worker nodes to join the fully HA Kubernetes cluster with dual load balancers and Keepalived VIP.

---

## Table of Contents
1. [Worker Node Architecture](#worker-node-architecture)
2. [Prerequisites](#prerequisites)
3. [Node Preparation](#node-preparation)
4. [Container Runtime Setup](#container-runtime)
5. [Kubernetes Installation](#kubernetes-installation-verification)
6. [Joining the HA Cluster](#joining-ha-cluster)
7. [Verification](#verification)
8. [Understanding the HA Benefits](#understanding-the-ha-benefits-ha-benefits)
8. [Troubleshooting](#troubleshooting)
8. [Phase Comparison: Worker Connection](#phase-comparison-worker-connection)
8. [Complete Cluster Status](#complete-cluster-status)

---

## Worker Node Architecture

### Worker Node in Full HA Setup

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    WORKER NODE IN FULL HA ARCHITECTURE                                  │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    HA Control Plane + Dual Load Balancers                       │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                    Virtual IP (VIP)                                     │   │   │
│   │   │                   192.168.29.100:6443                                   │   │   │
│   │   │                  (Keepalived - Floating)                                │   │   │
│   │   └────────────────────────────┬────────────────────────────────────────────┘   │   │
│   │                                │                                                │   │
│   │         ┌──────────────────────┴──────────────────────┐                         │   │
│   │         │                                             │                         │   │
│   │         ▼                                             ▼                         │   │
│   │   ┌─────────────┐                             ┌─────────────┐                   │   │
│   │   │   lbone     │◄─────────VRRP─────────────►│   lbtwo     │                    │   │
│   │   │  (PRIMARY)  │                             │  (BACKUP)   │                   │   │
│   │   │   .81       │                             │   .82       │                   │   │
│   │   └──────┬──────┘                             └──────┬──────┘                   │   │
│   │          │                                           │                          │   │
│   │          └──────────────────┬────────────────────────┘                          │   │
│   │                             │                                                   │   │
│   │         ┌───────────────────┼───────────────────┐                               │   │
│   │         │                   │                   │                               │   │
│   │         ▼                   ▼                   ▼                               │   │
│   │   ┌───────────┐       ┌───────────┐       ┌───────────┐                         │   │
│   │   │ masterone │       │ mastertwo │       │masterthree│                         │   │
│   │   │   .51     │       │   .52     │       │   .53     │                         │   │
│   │   └───────────┘       └───────────┘       └───────────┘                         │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                          │                                              │
│                                          │ kubelet connects to VIP: 192.168.29.100:6443 │
│                                          │ (NOT directly to individual masters or LBs)  │
│                                          ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Worker Node (workerone)                            │   │
│   │                              IP: 192.168.29.71                                  │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                              kubelet                                    │   │   │
│   │   │                    Connects to: 192.168.29.100:6443                     │   │   │
│   │   │                    (VIP - Automatic Failover at ALL layers)             │   │   │
│   │   └─────────────────────────────────┬───────────────────────────────────────┘   │   │
│   │                                     │                                           │   │
│   │                                     │ CRI (gRPC)                                │   │
│   │                                     ▼                                           │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                              CRI-O                                      │   │   │
│   │   │                        (Container Runtime)                              │   │   │
│   │   └─────────────────────────────────┬───────────────────────────────────────┘   │   │
│   │                                     │                                           │   │
│   │         ┌───────────────────────────┼───────────────────────────┐               │   │
│   │         │                           │                           │               │   │
│   │         ▼                           ▼                           ▼               │   │
│   │   ┌───────────┐              ┌───────────┐              ┌───────────┐           │   │
│   │   │   Pod A   │              │   Pod B   │              │   Pod C   │           │   │
│   │   │(Container)│              │(Container)│              │(Container)│           │   │
│   │   └───────────┘              └───────────┘              └───────────┘           │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                            kube-proxy                                   │   │   │
│   │   │              (Network Proxy - iptables/IPVS rules)                      │   │   │
│   │   └─────────────────────────────────────────────────────────────────────────┘   │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                           Calico CNI                                    │   │   │
│   │   │                     (Pod Networking - VXLAN/BGP)                        │   │   │
│   │   └─────────────────────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Connection Path for Worker Node

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         WORKER NODE CONNECTION PATH                                     │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   workerone (kubelet)                                                                   │
│         │                                                                               │
│         │ 1. DNS/hosts resolves VIP to IP? (No - VIP is the IP!)                        │
│         │                                                                               │
│         ▼                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                     VIP: 192.168.29.100:6443                                    │   │
│   │                                                                                 │   │
│   │   "Where does this IP live?"                                                    │   │
│   │   - Currently owned by lbone (MASTER)                                           │   │
│   │   - If lbone fails, Keepalived moves VIP to lbtwo                               │   │
│   │   - Worker never knows about the failover!                                      │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│         │                                                                               │
│         │ 2. Traffic arrives at active load balancer                                    │
│         │                                                                               │
│         ▼                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         Active HAProxy (lbone or lbtwo)                         │   │
│   │                                                                                 │   │
│   │   - Receives connection on port 6443                                            │   │
│   │   - Load balances to healthy master (round robin)                               │   │
│   │   - Backends: masterone:6443, mastertwo:6443, masterthree:6443                  │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│         │                                                                               │
│         │ 3. HAProxy forwards to one master                                             │
│         │                                                                               │
│         ▼                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    One of the Control Plane Nodes                               │   │
│   │                    (masterone / mastertwo / masterthree)                        │   │
│   │                                                                                 │   │
│   │   - API server processes request                                                │   │
│   │   - Reads/writes to etcd cluster                                                │   │
│   │   - Returns response through same path                                          │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

### Worker Node Information

| Setting | Value |
|---------|-------|
| Hostname | workerone |
| IP Address | 192.168.29.71 |
| OS | Ubuntu 22.04 |
| RAM | Minimum 1 GB |
| CPU | Minimum 1 Core |

### Required Connectivity

| Source | Destination | Port | Purpose |
|--------|-------------|------|---------|
| workerone | 192.168.29.100 (VIP) | 6443 | kubelet → API server |
| workerone | pod network | - | Pod-to-pod communication |

---

## Node Preparation

Run these commands on **workerone** (and any additional worker nodes).

### Step 1: Disable Swap

```bash
# Disable swap immediately
sudo swapoff -a

# Permanently disable swap in fstab
sudo sed -e '/swap/s/^/#/g' -i /etc/fstab

# Verify swap is disabled (should show 0)
free -h | grep Swap
```

### Step 2: Load Kernel Modules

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
lsmod | grep -E "overlay|br_netfilter"
```

### Step 3: Configure Kernel Parameters

```bash
# Create sysctl configuration
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Apply settings
sudo sysctl --system

# Verify critical parameters
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.ipv4.ip_forward
```

---

## Container Runtime

### Step 1: Set Version Variables

```bash
KUBERNETES_VERSION=v1.35
CRIO_VERSION=v1.35
```

### Step 2: Add Repositories and Install

```bash
# Install prerequisites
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

# Update and install packages
sudo apt-get update -y
sudo apt-get install -y cri-o cri-tools kubelet kubeadm kubectl

# Hold packages
sudo apt-mark hold kubelet kubeadm kubectl cri-o

# Start CRI-O
sudo systemctl enable --now crio.service
```

### Step 3: Verify CRI-O

```bash
# Check CRI-O service
sudo systemctl status crio.service --no-pager

# Verify CRI-O is working
sudo crictl version
```

---

## Kubernetes Installation Verification

### Verify Components

```bash
# Check versions
kubeadm version
kubelet --version
kubectl version --client
```

### Enable kubelet Service

```bash
# Enable kubelet (will start after joining cluster)
sudo systemctl enable kubelet.service

# Note: kubelet will crash-loop until cluster join - this is NORMAL
```

---

## Joining HA Cluster

### ⚠️ CRITICAL: Use the VIP for Join Command

The worker node must connect to the **VIP** (192.168.29.100), not directly to a master or individual load balancer.

### Join Command Format

```bash
kubeadm join <VIP>:6443 \
    --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>
```

### Execute Join Command

```bash
# Join the cluster through the VIP
sudo kubeadm join 192.168.29.100:6443 \
    --token 3dd75m.357oardeo93jsmp6 \
    --discovery-token-ca-cert-hash sha256:532f6ce4998198b64a08c3c7fcac941f3b059aa9a60c8cd42583631ed64cde1c
```

**Expected Output:**
```
[preflight] Running pre-flight checks
[preflight] Reading configuration from the cluster...
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap...

This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

### Verify kubelet Configuration

```bash
# Check where kubelet is connecting
sudo cat /var/lib/kubelet/kubeadm-flags.env

# Check kubelet config
sudo cat /var/lib/kubelet/config.yaml | grep server
```

---

## Verification

### On Control Plane Node

```bash
# Check node status
kubectl get nodes -o wide
```

**Expected Output:**
```
NAME           STATUS   ROLES           AGE     VERSION   INTERNAL-IP
masterone      Ready    control-plane   20m     v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   15m     v1.35.0   192.168.29.52
masterthree    Ready    control-plane   10m     v1.35.0   192.168.29.53
workerone      Ready    <none>          2m      v1.35.0   192.168.29.71
```

### Check Pods on Worker

```bash
# Check pods scheduled on workerone
kubectl get pods --all-namespaces -o wide --field-selector spec.nodeName=workerone
```

**Expected Output:**
```
NAMESPACE     NAME                READY   STATUS    RESTARTS   AGE   NODE
kube-system   calico-node-xxxxx   1/1     Running   0          2m    workerone
kube-system   kube-proxy-xxxxx    1/1     Running   0          2m    workerone
```

### On Worker Node

```bash
# Check running containers
sudo crictl ps

# Check kubelet status
sudo systemctl status kubelet --no-pager
```

### Test Application Deployment

```bash
# On control plane - create test deployment
kubectl create deployment nginx-test --image=nginx:alpine --replicas=3

# Check pod distribution
kubectl get pods -o wide
```

---

## Understanding the HA Benefits {#ha-benefits}

### Failure Scenario Testing

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    FAILURE SCENARIOS AND WORKER RESILIENCE                              │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   Scenario 1: lbone fails                                                               │
│   ────────────────────────                                                              │
│   workerone ──► VIP (192.168.29.100) ──► Keepalived moves VIP to lbtwo                  │
│   Result: ✅ Worker continues normal operation (brief connection retry)                │
│                                                                                         │
│   Scenario 2: masterone fails                                                           │
│   ──────────────────────────                                                            │
│   workerone ──► VIP ──► HAProxy ──► Routes to mastertwo or masterthree                  │
│   Result: ✅ Worker unaffected, HAProxy health check removed failed master             │
│                                                                                         │
│   Scenario 3: Both lbone and masterone fail                                             │
│   ─────────────────────────────────────────                                             │
│   workerone ──► VIP (on lbtwo) ──► HAProxy ──► Routes to mastertwo/masterthree          │
│   Result: ✅ Cluster still operational!                                                │
│                                                                                         │
│   Scenario 4: etcd node fails                                                           │
│   ────────────────────────                                                              │
│   etcd cluster maintains quorum (2/3 nodes)                                             │
│   Result: ✅ API server continues to function, worker unaffected                       │
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         FAILURE TOLERANCE SUMMARY                               │   │
│   │                                                                                 │   │
│   │   Layer              │ Can Tolerate │ Impact on Worker                          │   │
│   │   ───────────────────┼──────────────┼───────────────────────────────────────────│   │
│   │   etcd               │ 1 node       │ None (data layer transparent)             │   │
│   │   Load Balancer      │ 1 node       │ Brief retry (<3s failover)                │   │
│   │   Control Plane      │ 1 node       │ None (HAProxy routes to healthy)          │   │
│   │   Worker (self)      │ 0            │ Pods rescheduled on other workers         │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting

| Issue | Symptom | Solution |
|-------|---------|----------|
| Cannot reach VIP | `connection refused` | Check Keepalived: `ip a \| grep 192.168.29.100` |
| Join token expired | `error: token not found` | Generate new token on control plane |
| Node stays NotReady | CNI not running | Check Calico: `kubectl get pods -n kube-system` |
| Certificate error | `x509: certificate signed by unknown authority` | Use correct token and hash |
| Wrong endpoint | Still pointing to masterone | Update to use VIP: `192.168.29.100:6443` |

### Generate New Join Token

```bash
# On any control plane node
kubeadm token create --print-join-command
```

### Reset Worker Node

```bash
# On worker node
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d /var/lib/kubelet/* /var/lib/crio
sudo systemctl restart crio kubelet

# Then re-run join command with VIP
```

---

## Phase Comparison: Worker Connection

| Phase | API Server Endpoint | Failover |
|-------|---------------------|----------|
| Phase 1 | `192.168.29.51:6443` (masterone) | ❌ None (SPOF) |
| Phase 2 | `192.168.29.81:6443` (lbone) | ✅ Master failover (LB SPOF) |
| Phase 3 | `192.168.29.100:6443` (VIP) | ✅ Full HA (No SPOF) |

---

## Complete Cluster Status

```bash
kubectl get nodes -o wide
```

**Final Cluster Status:**
```
NAME           STATUS   ROLES           AGE   VERSION   INTERNAL-IP
masterone      Ready    control-plane   30m   v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   25m   v1.35.0   192.168.29.52
masterthree    Ready    control-plane   20m   v1.35.0   192.168.29.53
workerone      Ready    <none>          5m    v1.35.0   192.168.29.71
```
