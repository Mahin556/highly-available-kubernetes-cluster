# Multi-Master Control Plane Setup

## Complete Guide for HA Kubernetes Control Plane

This guide covers the initialization of the first control plane node and joining additional control plane nodes to form a highly available Kubernetes cluster with external etcd and HAProxy load balancer.

---

## Table of Contents
1. [Multi-Master Architecture](#multi-master-architecture)
2. [Node Preparation](#node-preparation)
3. [First Control Plane Initialization](#first-control-plane)
4. [kubectl Configuration](#kubectl-configuration)
5. [CNI Installation](#cni-installation)
6. [Joining Additional Control Planes](#joining-control-planes)
7. [Verification](#verification)
8. [Understanding the Output](#understanding-output)

---

## Multi-Master Architecture {#multi-master-architecture}

### Complete Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: MULTI-MASTER KUBERNETES CLUSTER                             │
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
│   │                              │ HTTPS :2379 (Client Cert)                        │   │
│   └──────────────────────────────┼──────────────────────────────────────────────────┘   │
│                                  │                                                      │
│                                  ▼                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    HAProxy Load Balancer (lbone)                                │   │
│   │                        192.168.29.81:6443                                       │   │
│   │                                                                                 │   │
│   │              TCP Load Balancing (Round Robin) + Health Checks                   │   │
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
│   │                 │   │                 │   │                 │                       │
│   │ [INITIALIZED]   │   │  [JOINING...]   │   │   [JOINED]      │                       │
│   └─────────────────┘   └─────────────────┘   └─────────────────┘                       │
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

### Control Plane Component Distribution

| Component | masterone | mastertwo | masterthree | Leader Election |
|-----------|-----------|-----------|-------------|-----------------|
| kube-apiserver | ✅ Active | ✅ Active | ✅ Active | All active (load balanced) |
| kube-controller-manager | ✅ Standby | ✅ Standby | ✅ Active | Yes (lease-based) |
| kube-scheduler | ✅ Active | ✅ Standby | ✅ Standby | Yes (lease-based) |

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
apt-get update -y
apt-get install -y software-properties-common curl gnupg

# Add Kubernetes repo
curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key |
    gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" |
    tee /etc/apt/sources.list.d/kubernetes.list

# Add CRI-O repo
curl -fsSL https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key |
    gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://download.opensuse.org/repositories/isv:/cri-o:/stable:/$CRIO_VERSION/deb/ /" |
    tee /etc/apt/sources.list.d/cri-o.list

# Install packages
apt-get update -y
apt-get install -y cri-o cri-tools kubelet kubeadm kubectl

# Hold packages
apt-mark hold kubelet kubeadm kubectl cri-o

# Start CRI-O
systemctl enable --now crio.service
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

# Load balancer endpoint (MANDATORY for HA)
controlPlaneEndpoint: "192.168.29.81:6443"

networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/16

# External etcd configuration
etcd:
  external:
    endpoints:
      - https://etcdone:2379
      - https://etcdtwo:2379
      - https://etcdthree:2379
    caFile: /etc/kubernetes/pki/etcd/ca.pem
    certFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client.pem
    keyFile: /etc/kubernetes/pki/etcd/apiserver-etcd-client-key.pem

# API server certificate SANs (CRITICAL for HA)
apiServer:
  certSANs:
    - "192.168.29.81"           # Load balancer IP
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
  advertiseAddress: 192.168.29.51   # masterone IP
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

**Key Configuration Points for HA:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `controlPlaneEndpoint` | `192.168.29.81:6443` | Load balancer address (used by all nodes) |
| `certSANs` | Multiple IPs/hostnames | Ensures certificates work with load balancer |
| `advertiseAddress` | `192.168.29.51` | This node's specific IP |

### Step 2: Pull Images and Initialize

```bash
# Pull required container images
sudo kubeadm config images pull
sleep 5

# Initialize the cluster
kubeadm init --config kubeadm-config.yaml --upload-certs --ignore-preflight-errors=all
```

### Step 3: Understanding the Init Output

The initialization output contains critical information:

```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You can now join any number of control-plane nodes by running the following on each as root:

  kubeadm join 192.168.29.81:6443 --token 5jcz0w.blyb5j7e572ia2z2 \
        --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7 \
        --control-plane --certificate-key 9a889b642a01cccef4c21f1e53a6960ce94bd06673ad3d196b685f5761fbd7f3

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.29.81:6443 --token 5jcz0w.blyb5j7e572ia2z2 \
        --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7
```

**Important Values to Save:**

| Value | Purpose | Expiry |
|-------|---------|--------|
| `--token` | Bootstrap token for authentication | 24 hours |
| `--discovery-token-ca-cert-hash` | CA hash for secure discovery | Permanent |
| `--certificate-key` | Key for decrypting control plane certs | **2 hours** |

### Step 4: Certificate SANs Verification

From the output, verify the API server certificate includes the load balancer:

```
[certs] apiserver serving cert is signed for DNS names 
[kubernetes kubernetes.default kubernetes.default.svc 
 kubernetes.default.svc.cluster.local masterone] 
and IPs [10.96.0.1 192.168.29.51 192.168.29.81 127.0.0.1]
```

✅ The load balancer IP `192.168.29.81` is included in the certificate SANs.

---

## kubectl Configuration {#kubectl-configuration}

Run on **masterone** (and optionally on other control planes):

```bash
# Create .kube directory
mkdir -p $HOME/.kube

# Copy admin configuration
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Set proper ownership
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify access
kubectl cluster-info
kubectl get nodes
```

**Expected Output:**
```
Kubernetes control plane is running at https://192.168.29.81:6443
CoreDNS is running at https://192.168.29.81:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

NAME         STATUS     ROLES           AGE   VERSION
masterone    NotReady   control-plane   2m    v1.35.0
```

---

## CNI Installation (Calico) {#cni-installation}

Run on **masterone**:

```bash
# Install Calico CNI
kubectl apply -f https://docs.tigera.io/calico/latest/manifests/calico.yaml

# Wait for Calico pods to be ready
kubectl -n kube-system wait --for=condition=ready pod -l k8s-app=calico-node --timeout=300s

# Check node status (should become Ready)
kubectl get nodes
```

**Expected Output:**
```
NAME         STATUS   ROLES           AGE   VERSION
masterone    Ready    control-plane   5m    v1.35.0
```

---

## Joining Additional Control Planes {#joining-control-planes}

### Step 1: Generate Join Commands (if needed)

If tokens expire or you need new ones:

```bash
# On masterone - Generate command for other control plane nodes
kubeadm token create --print-join-command --certificate-key \
$(kubeadm init phase upload-certs --upload-certs | tail -1)

# Generate command for worker nodes
kubeadm token create --print-join-command
```

### Step 2: Join mastertwo and masterthree

Run on **mastertwo** (192.168.29.52) and **masterthree** (192.168.29.53):

```bash
kubeadm join 192.168.29.81:6443 \
  --token 5jcz0w.blyb5j7e572ia2z2 \
  --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7 \
  --control-plane \
  --certificate-key 9a889b642a01cccef4c21f1e53a6960ce94bd06673ad3d196b685f5761fbd7f3
```

### Step 3: Understanding Join Output (masterthree example)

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

### Step 4: Configure kubectl on New Control Planes (Optional)

```bash
# On mastertwo and masterthree
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## Verification {#verification}

### Check All Control Plane Nodes

```bash
# On any control plane node
kubectl get nodes -o wide
```

**Expected Output:**
```
NAME           STATUS   ROLES           AGE     VERSION   INTERNAL-IP
masterone      Ready    control-plane   15m     v1.35.0   192.168.29.51
mastertwo      Ready    control-plane   5m      v1.35.0   192.168.29.52
masterthree    Ready    control-plane   2m      v1.35.0   192.168.29.53
```

### Check Control Plane Pods

```bash
kubectl get pods -n kube-system -o wide | grep -E "(apiserver|controller|scheduler)"
```

**Expected Output:**
```
kube-apiserver-masterone            1/1     Running   0   15m   192.168.29.51
kube-apiserver-mastertwo            1/1     Running   0   5m    192.168.29.52
kube-apiserver-masterthree          1/1     Running   0   2m    192.168.29.53
kube-controller-manager-masterone   1/1     Running   0   15m   192.168.29.51
kube-controller-manager-mastertwo   1/1     Running   0   5m    192.168.29.52
kube-controller-manager-masterthree 1/1     Running   0   2m    192.168.29.53
kube-scheduler-masterone            1/1     Running   0   15m   192.168.29.51
kube-scheduler-mastertwo            1/1     Running   0   5m    192.168.29.52
kube-scheduler-masterthree          1/1     Running   0   2m    192.168.29.53
```

### Check Leader Election

```bash
# Check controller manager leader
kubectl get endpoints -n kube-system kube-controller-manager -o yaml | grep control-plane.alpha.kubernetes.io/leader

# Check scheduler leader
kubectl get endpoints -n kube-system kube-scheduler -o yaml | grep control-plane.alpha.kubernetes.io/leader
```

### Verify Load Balancer Connectivity

```bash
# Test API server through load balancer
curl -k https://192.168.29.81:6443/livez

# Test direct connection to each master
curl -k https://192.168.29.51:6443/livez
curl -k https://192.168.29.52:6443/livez
curl -k https://192.168.29.53:6443/livez
```

**Expected Output:** `ok` from all endpoints.

### Check HAProxy Stats Page

Access: `http://192.168.29.81:8404`

All three backend servers should show **UP** (green).

### Check from ETCD nodes

```bash
unset ETCDCTL_ENDPOINTS
unset ETCDCTL_CACERT
unset ETCDCTL_CERT
unset ETCDCTL_KEY

export ENDPOINTS=https://etcdone:2379,https://etcdtwo:2379,https://etcdthree:2379
export ETCDCTL_CACERT=/etc/etcd/pki/ca.pem
export ETCDCTL_CERT=/etc/etcd/pki/apiserver-etcd-client.pem
export ETCDCTL_KEY=/etc/etcd/pki/apiserver-etcd-client-key.pem

etcdctl --endpoints=$ENDPOINTS get / --prefix --keys-only
```

---

## Understanding the Output {#understanding-output}

### Control Plane Join Process

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                    CONTROL PLANE JOIN SEQUENCE                                             │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                           │
│   1. [download-certs] Download certificates from kubeadm-certs Secret                     │
│                    ↓                                                                      │
│   2. [certs] Generate node-specific certificates (with correct SANs)                      │
│                    ↓                                                                      │
│   3. [kubeconfig] Generate kubeconfig files for local components                          │
│                    ↓                                                                      │
│   4. [control-plane] Create static Pod manifests                                          │
│                    ↓                                                                      │
│   5. [kubelet-start] Start kubelet and bootstrap TLS                                      │
│                    ↓                                                                      │
│   6. [mark-control-plane] Add control-plane label and taint                               │
│                    ↓                                                                      │
│   7. [control-plane-check] Wait for components to be healthy                              │
│                                                                                           │
│   ✅ Node successfully joined the HA control plane                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Certificate SANs for Each Node

| Node | Certificate SANs Include |
|------|-------------------------|
| masterone | 192.168.29.51, 192.168.29.81, masterone |
| mastertwo | 192.168.29.52, 192.168.29.81, mastertwo |
| masterthree | 192.168.29.53, 192.168.29.81, masterthree |

**Why This Matters:** Each API server certificate includes the load balancer IP, ensuring clients connecting through the load balancer don't get certificate errors.

---

## Reset Procedures (If Needed)

### Reset a Control Plane Node

```bash
# On the node to reset
sudo kubeadm reset -f
sudo rm -rf /etc/kubernetes /var/lib/etcd /var/lib/kubelet
sudo systemctl restart crio
sudo systemctl restart kubelet
```

### Remove Node from Cluster

```bash
# On a healthy control plane
kubectl delete node <node-name>
```

---

## Troubleshooting

| Issue | Symptom | Solution |
|-------|---------|----------|
| Certificate key expired | `error: certificate key not found` | Generate new key: `kubeadm init phase upload-certs --upload-certs` |
| Token expired | `error: token not found` | Create new token: `kubeadm token create --print-join-command` |
| Load balancer not reachable | Join fails | Verify HAProxy is running: `systemctl status haproxy` |
| etcd version warning | `WARNING ExternalEtcdVersion` | Can be ignored for lab; production should match versions |
| Node stays NotReady | CNI not ready | Wait for Calico or check `kubectl describe node` |

---

```bash
root@masterone:~# kubeadm init --config kubeadm-config.yaml --upload-certs --ignore-preflight-errors=all
[init] Using Kubernetes version: v1.35.0
[preflight] Running pre-flight checks
        [WARNING ExternalEtcdVersion]: this version of kubeadm only supports external etcd version >= 3.5.24-0. Current version: 3.5.21
        [WARNING ExternalEtcdVersion]: this version of kubeadm only supports external etcd version >= 3.5.24-0. Current version: 3.5.21
        [WARNING ExternalEtcdVersion]: this version of kubeadm only supports external etcd version >= 3.5.24-0. Current version: 3.5.21
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action beforehand using 'kubeadm config images pull'
[certs] Using certificateDir folder "/etc/kubernetes/pki"
[certs] Generating "ca" certificate and key
[certs] Generating "apiserver" certificate and key
[certs] apiserver serving cert is signed for DNS names [kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local masterone] and IPs [10.96.0.1 192.168.29.51 192.168.29.81 127.0.0.1]
[certs] Generating "apiserver-kubelet-client" certificate and key
[certs] Generating "front-proxy-ca" certificate and key
[certs] Generating "front-proxy-client" certificate and key
[certs] External etcd mode: Skipping etcd/ca certificate authority generation
[certs] External etcd mode: Skipping etcd/server certificate generation
[certs] External etcd mode: Skipping etcd/peer certificate generation
[certs] External etcd mode: Skipping etcd/healthcheck-client certificate generation
[certs] External etcd mode: Skipping apiserver-etcd-client certificate generation
[certs] Generating "sa" key and public key
[kubeconfig] Using kubeconfig folder "/etc/kubernetes"
[kubeconfig] Writing "admin.conf" kubeconfig file
[kubeconfig] Writing "super-admin.conf" kubeconfig file
[kubeconfig] Writing "kubelet.conf" kubeconfig file
[kubeconfig] Writing "controller-manager.conf" kubeconfig file
[kubeconfig] Writing "scheduler.conf" kubeconfig file
[control-plane] Using manifest folder "/etc/kubernetes/manifests"
[control-plane] Creating static Pod manifest for "kube-apiserver"
[control-plane] Creating static Pod manifest for "kube-controller-manager"
[control-plane] Creating static Pod manifest for "kube-scheduler"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
[patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Starting the kubelet
[wait-control-plane] Waiting for the kubelet to boot up the control plane as static Pods from directory "/etc/kubernetes/manifests"
[kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
[kubelet-check] The kubelet is healthy after 502.563419ms
[control-plane-check] Waiting for healthy control plane components. This can take up to 4m0s
[control-plane-check] Checking kube-apiserver at https://192.168.29.51:6443/livez
[control-plane-check] Checking kube-controller-manager at https://127.0.0.1:10257/healthz
[control-plane-check] Checking kube-scheduler at https://127.0.0.1:10259/livez
[control-plane-check] kube-controller-manager is healthy after 2.013776566s
[control-plane-check] kube-scheduler is healthy after 6.904537012s
[control-plane-check] kube-apiserver is healthy after 17.005135802s
[upload-config] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
[kubelet] Creating a ConfigMap "kubelet-config" in namespace kube-system with the configuration for the kubelets in the cluster
[upload-certs] Storing the certificates in Secret "kubeadm-certs" in the "kube-system" Namespace
[upload-certs] Using certificate key:
9a889b642a01cccef4c21f1e53a6960ce94bd06673ad3d196b685f5761fbd7f3
[mark-control-plane] Marking the node masterone as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
[mark-control-plane] Marking the node masterone as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
[bootstrap-token] Using token: 5jcz0w.blyb5j7e572ia2z2
[bootstrap-token] Configuring bootstrap tokens, cluster-info ConfigMap, RBAC Roles
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to get nodes
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
[bootstrap-token] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
[bootstrap-token] Configured RBAC rules to allow certificate rotation for all node client certificates in the cluster
[bootstrap-token] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
[kubelet-finalize] Updating "/etc/kubernetes/kubelet.conf" to point to a rotatable kubelet client certificate and key
[addons] Applied essential addon: CoreDNS
[addons] Applied essential addon: kube-proxy

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of control-plane nodes running the following command on each as root:

  kubeadm join 192.168.29.81:6443 --token 5jcz0w.blyb5j7e572ia2z2 \
        --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7 \
        --control-plane --certificate-key 9a889b642a01cccef4c21f1e53a6960ce94bd06673ad3d196b685f5761fbd7f3

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If necessary, you can use
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.29.81:6443 --token 5jcz0w.blyb5j7e572ia2z2 \
        --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7
```
```bash
root@masterthree:~#   kubeadm join 192.168.29.81:6443 --token 5jcz0w.blyb5j7e572ia2z2 \
        --discovery-token-ca-cert-hash sha256:64c16b3fc0720148e2ffaa6da54edfed734e8674536bfbcc6d22116409d245b7 \
        --control-plane --certificate-key 9a889b642a01cccef4c21f1e53a6960ce94bd06673ad3d196b685f5761fbd7f3
[preflight] Running pre-flight checks
[preflight] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[preflight] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
[preflight] Running pre-flight checks before initializing the new control plane instance
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action beforehand using 'kubeadm config images pull'
[download-certs] Downloading the certificates in Secret "kubeadm-certs" in the "kube-system" Namespace
[download-certs] Saving the certificates to the folder: "/etc/kubernetes/pki"
[certs] Using certificateDir folder "/etc/kubernetes/pki"
[certs] Generating "apiserver" certificate and key
[certs] apiserver serving cert is signed for DNS names [kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local masterone masterthree] and IPs [10.96.0.1 192.168.29.53 192.168.29.81 192.168.29.51 127.0.0.1]
[certs] Generating "apiserver-kubelet-client" certificate and key
[certs] Generating "front-proxy-client" certificate and key
[certs] Valid certificates and keys now exist in "/etc/kubernetes/pki"
[certs] Using the existing "sa" key
[kubeconfig] Generating kubeconfig files
[kubeconfig] Using kubeconfig folder "/etc/kubernetes"
[kubeconfig] Writing "admin.conf" kubeconfig file
[kubeconfig] Writing "controller-manager.conf" kubeconfig file
[kubeconfig] Writing "scheduler.conf" kubeconfig file
[control-plane] Using manifest folder "/etc/kubernetes/manifests"
[control-plane] Creating static Pod manifest for "kube-apiserver"
[control-plane] Creating static Pod manifest for "kube-controller-manager"
[control-plane] Creating static Pod manifest for "kube-scheduler"
[check-etcd] Skipping etcd check in external mode
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
[patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[control-plane-join] Using external etcd - no local stacked instance added
[kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
[kubelet-check] The kubelet is healthy after 1.504110672s
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap
[mark-control-plane] Marking the node masterthree as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
[mark-control-plane] Marking the node masterthree as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
[control-plane-check] Waiting for healthy control plane components. This can take up to 4m0s
[control-plane-check] Checking kube-apiserver at https://192.168.29.53:6443/livez
[control-plane-check] Checking kube-controller-manager at https://127.0.0.1:10257/healthz
[control-plane-check] Checking kube-scheduler at https://127.0.0.1:10259/livez
[control-plane-check] kube-controller-manager is healthy after 23.507531ms
[control-plane-check] kube-scheduler is healthy after 40.963073ms
[control-plane-check] kube-apiserver is healthy after 2.502955256s

This node has joined the cluster and a new control plane instance was created:

* Certificate signing request was sent to apiserver and approval was received.
* The Kubelet was informed of the new secure connection details.
* Control plane label and taint were applied to the new node.
* The Kubernetes control plane instances scaled up.


To start administering your cluster from this node, you need to run the following as a regular user:

        mkdir -p $HOME/.kube
        sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
        sudo chown $(id -u):$(id -g) $HOME/.kube/config

Run 'kubectl get nodes' to see this node join the cluster.
```