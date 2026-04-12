# Complete Vagrant-Based Kubernetes Lab Setup

## Production-Ready Kubernetes Cluster with External etcd

This comprehensive guide provides a complete Vagrant-based Kubernetes lab environment with external etcd cluster, including all necessary configurations and explanations.

---

## Table of Contents
1. [Lab Architecture Overview](#lab-architecture)
2. [Vagrant Environment Specification](#vagrant-specs)
3. [Complete Vagrantfile](#vagrantfile)
4. [Provisioning Scripts](#provisioning)
5. [Deployment Workflow](#deployment-workflow)
6. [Verification & Testing](#testing)
7. [Troubleshooting & Maintenance](#troubleshooting)

---

## Lab Architecture Overview {#lab-architecture}

### Infrastructure Design

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                         KUBERNETES LAB ARCHITECTURE                                  │
│                    External etcd + Single Control Plane + Worker                     │
└──────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────┐
│  SERVER 2 (192.168.29.x)                                                            │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐│
│  │                         EXTERNAL ETCD CLUSTER (HA DATA LAYER)                   ││
│  ├─────────────────────────────────────────────────────────────────────────────────┤│
│  │                                                                                 ││
│  │  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐              ││
│  │  │    ETCD-1       │    │    ETCD-2       │    │    ETCD-3       │              ││
│  │  │─────────────────│    │─────────────────│    │─────────────────│              ││
│  │  │ Host: etcdone   │    │ Host: etcdtwo   │    │ Host: etcdthree │              ││
│  │  │ IP:   192.168.29.61  │ IP:   192.168.29.62  │ IP:   192.168.29.63 │          ││
│  │  │ RAM:  1 GB       │    │ RAM:  1 GB       │    │ RAM:  1 GB       │           ││
│  │  │ CPU:  1 Core     │    │ CPU:  1 Core     │    │ CPU:  1 Core     │           ││
│  │  │ OS:   Ubuntu 22.04   │ OS:   Ubuntu 22.04   │ OS:   Ubuntu 22.04   │         ││
│  │  └────────┬────────┘    └────────┬────────┘    └────────┬────────┘              ││
│  │           │                      │                      │                       ││
│  │           └──────────────────────┼──────────────────────┘                       ││
│  │                                  │                                              ││
│  │                    ┌─────────────┴─────────────┐                                ││
│  │                    │    RAFT CONSENSUS         │                                ││
│  │                    │    Port: 2380 (TLS)       │                                ││
│  │                    └─────────────┬─────────────┘                                ││
│  │                                  │                                              ││
│  │                    ┌─────────────┴─────────────┐                                ││
│  │                    │    CLIENT API             │                                ││
│  │                    │    Port: 2379 (TLS)       │                                ││
│  │                    └───────────────────────────┘                                ││
│  └─────────────────────────────────────────────────────────────────────────────────┘│
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐│
│  │                              WORKER NODE                                        ││
│  ├─────────────────────────────────────────────────────────────────────────────────┤│
│  │                                                                                 ││
│  │  ┌─────────────────────────────────────────────────────────────────────────────┐││
│  │  │                           workerone                                         │││
│  │  │─────────────────────────────────────────────────────────────────────────────│││
│  │  │ IP: 192.168.29.71  │  RAM: 1 GB  │  CPU: 1 Core  │  OS: Ubuntu 22.04        │││
│  │  └─────────────────────────────────────────────────────────────────────────────┘││
│  │                                                                                 ││
│  │  ┌─────────────────────────────────────────────────────────────────────────────┐││
│  │  │                         RUNNING WORKLOADS                                   │││
│  │  │                                                                             │││
│  │  │  ┌───────────┐      ┌───────────┐      ┌───────────┐                        │││
│  │  │  │   Pod A   │      │   Pod B   │      │   Pod C   │                        │││
│  │  │  │  (nginx)  │      │  (redis)  │      │   (app)   │                        │││
│  │  │  └───────────┘      └───────────┘      └───────────┘                        │││
│  │  └─────────────────────────────────────────────────────────────────────────────┘││
│  │                                                                                 ││
│  │  Components: kubelet │ kube-proxy │ CRI-O                                       ││
│  └─────────────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────┐
│  SERVER 1 (192.168.29.x)                                                            │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐│
│  │                           CONTROL PLANE NODE                                    ││
│  ├─────────────────────────────────────────────────────────────────────────────────┤│
│  │                                                                                 ││
│  │  ┌─────────────────────────────────────────────────────────────────────────────┐││
│  │  │                           masterone                                         │││
│  │  │─────────────────────────────────────────────────────────────────────────────│││
│  │  │ IP: 192.168.29.51  │  RAM: 2 GB  │  CPU: 2 Cores  │  OS: Ubuntu 22.04       │││
│  │  └─────────────────────────────────────────────────────────────────────────────┘││
│  │                                                                                 ││
│  │  ┌─────────────────────────────────────────────────────────────────────────────┐││
│  │  │                      CONTROL PLANE COMPONENTS                               │││
│  │  │                                                                             │││
│  │  │  ┌───────────────┐    ┌───────────────┐    ┌───────────────┐                │││
│  │  │  │  API Server   │    │  Controller   │    │   Scheduler   │                │││
│  │  │  │   Port: 6443  │    │    Manager    │    │               │                │││
│  │  │  └───────┬───────┘    └───────────────┘    └───────────────┘                │││
│  │  │          │                                                                  │││
│  │  │          │  ┌─────────────────────────────────────────────────────────────┐ │││
│  │  │          └──►         ETCD CLIENT CONNECTION (HTTPS :2379)                │ │││
│  │  │             │  Certificate: apiserver-etcd-client.pem                     │ │││
│  │  │             └─────────────────────────────────────────────────────────────┘ │││
│  │  └─────────────────────────────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              NETWORK COMMUNICATION                                   │
├──────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│   ┌─────────────────┐                                                                │
│   │   Control Plane │ ──── HTTPS :6443 ────►  Worker Node                            │
│   │     (Master)    │                                                                │
│   └────────┬────────┘                                                                │
│            │                                                                         │
│            └─────────── HTTPS :2379 ────►  etcd Cluster (etcd-1, etcd-2, etcd-)      │
│                                                                                      │
│   etcd-1 ──── HTTPS :2380 ────► etcd-2                                               │
│   etcd-1 ──── HTTPS :2380 ────► etcd-3                                               │
│   etcd-2 ──── HTTPS :2380 ────► etcd-3                                               │
│                                                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐│
│   │  Pod Network CIDR:    192.168.0.0/16  (Calico CNI)                              ││
│   │  Service Network CIDR: 10.96.0.0/16                                             ││
│   └─────────────────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────────────────┘
```

### Node Specifications

| Role | Hostname | FQDN | IP Address | OS | RAM | CPU | Vagrant Box |
|------|----------|------|------------|-----|-----|-----|-------------|
| **etcd-1** | etcdone | etcdone.example.com | 192.168.29.61 | Ubuntu 22.04 | 1GB | 1 | ubuntu/jammy64 |
| **etcd-2** | etcdtwo | etcdtwo.example.com | 192.168.29.62 | Ubuntu 22.04 | 1GB | 1 | ubuntu/jammy64 |
| **etcd-3** | etcdthree | etcdthree.example.com | 192.168.29.63 | Ubuntu 22.04 | 1GB | 1 | ubuntu/jammy64 |
| **Master** | masterone | masterone.example.com | 192.168.29.51 | Ubuntu 22.04 | 2GB | 2 | ubuntu/jammy64 |
| **Worker** | workerone | workerone.example.com | 192.168.29.71 | Ubuntu 22.04 | 1GB | 1 | ubuntu/jammy64 |

### Certificate Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              Certificate Infrastructure                                    │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                           │
│                         ┌─────────────────────────────┐                                   │
│                         │     etcd CA (ca.pem)        │                                   │
│                         │     Private: ca-key.pem     │                                   │
│                         └──────────────┬──────────────┘                                   │
│                                        │                                                  │
│              ┌─────────────────────────┼─────────────────────────┐                        │
│              │                         │                         │                        │
│              ▼                         ▼                         ▼                        │
│   ┌─────────────────────┐   ┌─────────────────────┐   ┌─────────────────────┐            │
│   │   etcd Server Cert  │   │   etcd Server Cert  │   │   etcd Server Cert  │            │
│   │   (etcd.pem)        │   │   (etcd.pem)        │   │   (etcd.pem)        │            │
│   │   Key: etcd-key.pem │   │   Key: etcd-key.pem │   │   Key: etcd-key.pem │            │
│   │                     │   │                     │   │                     │            │
│   │   Used by: etcd-1   │   │   Used by: etcd-2   │   │   Used by: etcd-3   │            │
│   │   For: Server/Peer  │   │   For: Server/Peer  │   │   For: Server/Peer  │            │
│   └─────────────────────┘   └─────────────────────┘   └─────────────────────┘            │
│                                                                                           │
│              ┌─────────────────────────────────────────────────────────┐                  │
│              │                                                         │                  │
│              ▼                                                         │                  │
│   ┌─────────────────────────────────────────────────────────┐          │                  │
│   │         API Server Client Certificate                    │          │                  │
│   │         (apiserver-etcd-client.pem)                      │          │                  │
│   │         Key: apiserver-etcd-client-key.pem               │          │                  │
│   │                                                          │          │                  │
│   │         Used by: kube-apiserver on masterone             │          │                  │
│   │         For: Client authentication to etcd               │          │                  │
│   └─────────────────────────────────────────────────────────┘          │                  │
│                                                                          │                  │
│   Note: Same etcd.pem and key used on all etcd nodes for simplicity      │                  │
│         (acceptable for lab environments)                                │                  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Vagrant Environment Setup

```bash
# On server1
vagrant up masterone

# On server2
vagrant up etcdone etcdtwo etcdthree
vagrant up workerone
```
```bash
# On server1
vagrant halt masterone

# On server2
vagrant halt etcdone etcdtwo etcdthree
vagrant halt workerone
```
```bash
# On server1
vagrant destroy masterone

# On server2
vagrant destroy etcdone etcdtwo etcdthree
vagrant destroy workerone
```

This lab is a small, clean Kubernetes setup designed to clearly show how **etcd and the control plane work together**.

There are **three etcd nodes** running on separate machines. Together they form an **etcd cluster** that stores all Kubernetes data such as cluster state, pod information, and configuration. The etcd nodes communicate with each other using the Raft protocol and require a majority (2 out of 3) to stay healthy. All etcd nodes use the **same TLS certificate and key**, signed by a single **etcd CA**, which is acceptable and common for lab environments.

There is **one master node** that runs the Kubernetes control plane components (kube-apiserver, scheduler, and controller manager). The master does **not store data locally**. Instead, it securely connects to the external etcd cluster over HTTPS. For this connection, the API server uses a **separate client certificate** (`apiserver-etcd-client.pem`) that is also signed by the same etcd CA. This separation is required for security and identity verification.

There is **one worker node** that runs application workloads. The worker node never talks to etcd directly. It communicates only with the master node (kube-apiserver), which then reads or writes data to etcd on its behalf.

Overall, the infrastructure clearly separates responsibilities:  
**etcd handles data**, **the master controls the cluster**, and **the worker runs applications**, all secured using TLS with a shared CA and properly scoped certificates.


## Reference:-
- https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
- https://github.com/cloudflare/cfssl
- https://youtu.be/YUrAXr5MJ0c?si=qhyMs1eB_43qLDDX
- https://youtu.be/TLDhHvJOGi8?si=rOq9uDNn5ofNAhdB
- https://youtu.be/dQ5zsJEX47s?si=w0XuyDmEnP01mIPg
- https://youtu.be/gYNEUC9paW8?si=2Zy6dMzL4p81vj8a
- https://github.com/networknuts/kubernetes/blob/master/scripts/cluster-setup-manager-1.35.txt
- https://github.com/networknuts/kubernetes/blob/master/scripts/cluster-setup-node-1.35.txt
- https://github.com/networknuts/kubernetes/blob/master/ch-10-high-value-extra/etcd-cluster-understanding
- https://youtu.be/Apwbp4-CZno?si=QAjPj6KG944inyWJ
- https://youtu.be/1huWcFuESYg?si=CLjKU7uuMunYFTgG
- https://github.com/justmeandopensource/kubernetes/blob/master/kubeadm-external-etcd/3%20setup-kubernetes-with-external-etcd.md