# Phase 2: Worker Node Setup for Multi-Master Cluster

## Complete Worker Node Configuration Guide

This guide covers the setup and configuration of worker nodes to join the multi-master Kubernetes cluster with HAProxy load balancer.

---

## Table of Contents
1. [Worker Node Architecture](#worker-architecture)
2. [Prerequisites](#prerequisites)
3. [Node Preparation](#node-preparation)
4. [Container Runtime Setup](#container-runtime)
5. [Kubernetes Installation](#kubernetes-installation)
6. [Joining the HA Cluster](#joining-ha-cluster)
7. [Verification](#verification)
8. [Understanding Load Balancer Benefits](#lb-benefits)

---

## Worker Node Architecture {#worker-architecture}

### Worker Node in Multi-Master Setup

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    WORKER NODE IN MULTI-MASTER ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    HA Control Plane (3 Masters + Load Balancer)                 │   │
│   │                                                                                 │   │
│   │   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                       │   │
│   │   │  masterone  │     │  mastertwo  │     │ masterthree │                       │   │
│   │   │   .51:6443  │     │   .52:6443  │     │   .53:6443  │                       │   │
│   │   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘                       │   │
│   │          │                   │                   │                              │   │
│   │          └───────────────────┼───────────────────┘                              │   │
│   │                              │                                                  │   │
│   │                    ┌─────────▼─────────┐                                        │   │
│   │                    │   HAProxy (lbone)  │                                       │   │
│   │                    │    .81:6443        │                                       │   │
│   │                    └─────────┬─────────┘                                        │   │
│   └──────────────────────────────┼──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│                                  │ kubelet connects to lbone:6443                       │
│                                  │ (NOT directly to individual masters)                 │
│                                  ▼                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Worker Node (workerone)                            │   │
│   │                              IP: 192.168.29.71                                  │   │
│   │                                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │                              kubelet                                    │   │   │
│   │   │                    Connects to: 192.168.29.81:6443                      │   │   │
│   │   │                    (Load Balancer - Automatic Failover)                 │   │   │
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
│   │   │ (Container)│              │ (Container)│              │ (Container)│        │   │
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

### Key Difference from Phase 1

| Aspect | Phase 1 (Single Master) | Phase 2 (Multi-Master) |
|--------|-------------------------|------------------------|
| **kubelet API Endpoint** | masterone:6443 | lbone:6443 |
| **Failover** | ❌ None (SPOF) | ✅ Automatic via HAProxy |
| **Control Plane Maintenance** | Cluster unavailable | Cluster remains operational |

---

## Prerequisites {#prerequisites}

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
| workerone | lbone | 6443 | kubelet → API server |
| workerone | pod network | - | Pod-to-pod communication |

---

## Node Preparation {#node-preparation}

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

## Container Runtime Setup {#container-runtime}

### Step 1: Set Version Variables

```bash
KUBERNETES_VERSION=v1.35
CRIO_VERSION=v1.35
```

### Step 2: Add Repositories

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
```

### Step 3: Install Packages

```bash
# Update package lists
sudo apt-get update -y

# Install CRI-O and Kubernetes components
sudo apt-get install -y cri-o cri-tools kubelet kubeadm kubectl

# Hold packages to prevent unintended upgrades
sudo apt-mark hold kubelet kubeadm kubectl cri-o

# Start and enable CRI-O
sudo systemctl enable --now crio.service
```

### Step 4: Verify CRI-O

```bash
# Check CRI-O service status
sudo systemctl status crio.service --no-pager

# Verify CRI-O is working
sudo crictl version
```

---

## Kubernetes Installation Verification {#kubernetes-installation}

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

# Note: kubelet will be in crash loop until cluster join
# This is NORMAL behavior
```

---

## Joining the HA Cluster {#joining-ha-cluster}

### Step 1: Understand the Join Command

The join command for Phase 2 points to the **load balancer**, not a specific master:

```
kubeadm join <load-balancer-ip>:6443 \
    --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>
```

**Why Point to Load Balancer?**
- Automatic failover if one master fails
- No need to update worker configuration when masters change
- Single, stable endpoint for all workers

### Step 2: Execute Join Command

**Important:** Use the join command from your cluster initialization. The token below is an example.

```bash
# Join the cluster through the load balancer
sudo kubeadm join 192.168.29.81:6443 \
    --token 5jcz0w.blyb5j7e572ia2z2 \
    --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7
```

**Note:** If you're using the Phase 1 join command (pointing to masterone directly), update it to point to the load balancer:

```bash
# ❌ Phase 1 style (direct to master)
kubeadm join 192.168.29.51:6443 --token ...

# ✅ Phase 2 style (through load balancer)
kubeadm join 192.168.29.81:6443 --token ...
```

### Step 3: Expected Output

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

### Step 4: Verify kubelet Configuration

```bash
# Check kubelet is connecting to load balancer
sudo cat /var/lib/kubelet/kubeadm-flags.env
```

**Expected Output:**
```
KUBELET_KUBEADM_ARGS="--hostname-override=workerone --pod-infra-container-image=..."
```

The kubelet config points to the load balancer:
```bash
sudo cat /var/lib/kubelet/config.yaml | grep server
```

---

## Verification {#verification}

### On Control Plane Node

```bash
# Check node status
kubectl get nodes -o wide
```

**Expected Output:**
```
NAME           STATUS   ROLES           AGE     VERSION   INTERNAL-IP
masterone      Ready    control-plane   20m     v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   10m     v1.35.0   192.168.29.52
masterthree    Ready    control-plane   5m      v1.35.0   192.168.29.53
workerone      Ready    <none>          2m      v1.35.0   192.168.29.71
```

### Check Pods on Worker

```bash
# Check pods scheduled on workerone
kubectl get pods --all-namespaces -o wide --field-selector spec.nodeName=workerone
```

**Expected Output:**
```
NAMESPACE     NAME                READY   STATUS    RESTARTS   AGE   IP          NODE
kube-system   calico-node-xxxxx   1/1     Running   0          2m    10.96.x.x   workerone
kube-system   kube-proxy-xxxxx    1/1     Running   0          2m    10.96.x.x   workerone
```

### On Worker Node

```bash
# Check running containers
sudo crictl ps

# Check kubelet status
sudo systemctl status kubelet --no-pager

# Check kubelet logs
sudo journalctl -u kubelet -f --lines=10
```

### Test Workload Scheduling

```bash
# On control plane - create test deployment
kubectl create deployment nginx-test --image=nginx:alpine --replicas=2

# Check where pods are scheduled
kubectl get pods -o wide
```

---

## Understanding Load Balancer Benefits {#lb-benefits}

### Worker Node Resilience

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    LOAD BALANCER BENEFITS FOR WORKER NODES                                 │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                           │
│   Scenario: masterone fails                                                               │
│                                                                                           │
│   Phase 1 (No Load Balancer):                                                             │
│   ───────────────────────────                                                             │
│   workerone ──────────────────────────────────────────────► masterone (DOWN)              │
│   Result: kubelet cannot communicate with API server                                      │
│           Node becomes NotReady after timeout                                              │
│           ❌ Cluster partially degraded                                                    │
│                                                                                           │
│   Phase 2 (With Load Balancer):                                                           │
│   ─────────────────────────────                                                            │
│   workerone ──► lbone:6443 ──► mastertwo (UP)                                            │
│   Result: HAProxy automatically routes to healthy master                                   │
│           kubelet continues normal operation                                               │
│           ✅ No disruption to worker node                                                  │
│                                                                                           │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐    │
│   │                         HAProxy Health Check Flow                                  │    │
│   │                                                                                    │    │
│   │   1. HAProxy detects masterone DOWN (failed TCP check)                             │    │
│   │   2. HAProxy removes masterone from backend pool                                    │    │
│   │   3. All new connections route to mastertwo/masterthree                            │    │
│   │   4. Existing connections gracefully complete                                       │    │
│   │   5. kubelet on workerone unaffected                                                │    │
│   └─────────────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### kubelet Configuration Comparison

| Phase | API Server Endpoint | Failover |
|-------|---------------------|----------|
| Phase 1 | `192.168.29.51:6443` (masterone) | ❌ Manual reconfiguration needed |
| Phase 2 | `192.168.29.81:6443` (lbone) | ✅ Automatic via HAProxy |

---

## Troubleshooting

### Common Issues

| Issue | Symptom | Solution |
|-------|---------|----------|
| Join command expired | `error: token not found` | Generate new token on control plane |
| Cannot reach load balancer | `connection refused` | Check HAProxy: `systemctl status haproxy` |
| Node stays NotReady | CNI not running | Check Calico pods: `kubectl get pods -n kube-system` |
| Certificate error | `x509: certificate signed by unknown authority` | Use correct token and hash from control plane |
| Wrong join endpoint | Still pointing to masterone | Update join command to use `192.168.29.81:6443` |

### Generate New Join Token

```bash
# On any control plane node
kubeadm token create --print-join-command
```

### Reset Worker Node (If Needed)

```bash
# On worker node
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d
sudo rm -rf /var/lib/kubelet/*
sudo rm -rf /var/lib/crio
sudo systemctl restart crio
sudo systemctl restart kubelet

# Then re-run join command
```

---

## Complete Cluster Status

After successfully joining workerone:

```bash
kubectl get nodes -o wide
```

**Final Cluster Status:**
```
NAME           STATUS   ROLES           AGE   VERSION   INTERNAL-IP
masterone      Ready    control-plane   25m   v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   15m   v1.35.0   192.168.29.52
masterthree    Ready    control-plane   10m   v1.35.0   192.168.29.53
workerone      Ready    <none>          5m    v1.35.0   192.168.29.71
```
