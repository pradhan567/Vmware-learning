# VMware Basics: The Company and Products

## What is VMware?

VMware is a company that makes virtualization software. Founded in 1998. Now owned by Broadcom (as of 2023).

They're the **dominant player** in enterprise virtualization. When someone says "we use VMware," they usually mean VMware vSphere.

---

## VMware Products You'll Actually Use

### 1. VMware ESXi (The Hypervisor)

This is the Type 1 hypervisor. It installs directly on bare metal servers.

```
Physical Server
      │
      ▼
   ESXi (Hypervisor)
      │
      ├── VM 1
      ├── VM 2
      └── VM 3
```

**Key facts:**
- Free version exists (limited features)
- Licensed version = more features
- Managed via web interface or vCenter
- This is what actually runs your VMs

### 2. VMware vCenter Server

The **management layer**. Controls multiple ESXi hosts from one place.

```
                    vCenter Server
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
    ESXi Host 1     ESXi Host 2     ESXi Host 3
    (10 VMs)        (15 VMs)        (12 VMs)
```

**What it does:**
- Centralized management of all hosts
- VM migration between hosts
- Resource scheduling
- Templates and cloning
- Permissions and access control
- Monitoring and alerts

**Without vCenter:** You manage each ESXi host individually. Pain.
**With vCenter:** One interface to rule them all.

### 3. VMware vSphere

This is the **product suite name**. vSphere = ESXi + vCenter + features.

When someone says "we run vSphere 8," they mean:
- ESXi 8 on their hosts
- vCenter 8 for management
- All the enterprise features that come with it

---

## The Licensing Reality

VMware licensing is complex and expensive. Here's the simplified version:

| Edition | What You Get |
|---------|--------------|
| **ESXi Free** | Basic hypervisor, no vCenter, no API automation |
| **vSphere Essentials** | 3 hosts max, basic vCenter |
| **vSphere Standard** | Full features, per-CPU licensing |
| **vSphere Enterprise Plus** | Everything, including DRS, vMotion, etc. |

**For your job:** You'll likely work with Standard or Enterprise Plus because you need:
- vCenter API (for Terraform/Ansible)
- vMotion (live VM migration)
- DRS (automatic load balancing)
- Templates and cloning

---

## Key Features You Must Know

### vMotion
Move a running VM from one host to another with zero downtime.

**Use case:** Host needs maintenance? Move VMs off it first.

### Storage vMotion
Move a VM's disk files from one storage to another while VM is running.

### DRS (Distributed Resource Scheduler)
Automatically balances VMs across hosts based on resource usage.

**Use case:** One host is overloaded? DRS moves VMs to less busy hosts.

### HA (High Availability)
If a host crashes, automatically restart its VMs on other hosts.

**Use case:** Hardware failure at 3 AM? VMs come back up automatically.

### Templates
A frozen VM image used to create new VMs quickly.

**Use case:** Create a "Jenkins Agent" template. Clone it 50 times. All identical.

### Snapshots
Point-in-time capture of VM state (disk + memory optional).

**Use case:** About to do something risky? Snapshot first. Screw up? Revert.

---

## How You'll Interact with VMware

### vSphere Web Client
Browser-based UI for vCenter. This is where you:
- Create/delete VMs
- Monitor performance
- Configure networking
- Manage storage

### PowerCLI
VMware's PowerShell module. Command-line automation.

```powershell
# Example: Get all VMs
Get-VM

# Example: Power on a VM
Start-VM -VM "jenkins-agent-01"
```

### vSphere API
REST API for automation. This is what Terraform uses.

### govc
Command-line tool for vSphere. Written in Go. Fast.

```bash
# Example: List VMs
govc ls /datacenter/vm/

# Example: Power on VM
govc vm.power -on jenkins-agent-01
```

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        vCenter Server                        │
│                    (Management + API)                        │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   ESXi Host 1   │ │   ESXi Host 2   │ │   ESXi Host 3   │
│                 │ │                 │ │                 │
│  ┌───┐ ┌───┐   │ │  ┌───┐ ┌───┐   │ │  ┌───┐ ┌───┐   │
│  │VM1│ │VM2│   │ │  │VM4│ │VM5│   │ │  │VM7│ │VM8│   │
│  └───┘ └───┘   │ │  └───┘ └───┘   │ │  └───┘ └───┘   │
│  ┌───┐         │ │  ┌───┐         │ │  ┌───┐         │
│  │VM3│         │ │  │VM6│         │ │  │VM9│         │
│  └───┘         │ │  └───┘         │ │  └───┘         │
└─────────────────┘ └─────────────────┘ └─────────────────┘
        │                   │                   │
        └───────────────────┴───────────────────┘
                            │
                   Shared Storage (SAN/NAS)
```

---

## What's Next?

Next file: Deep dive into ESXi—the hypervisor itself.
