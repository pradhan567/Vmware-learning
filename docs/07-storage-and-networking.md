# Storage and Networking in VMware

## Storage: Where VMs Live

VMs are just files. Those files need to live somewhere. That somewhere is **storage**.

---

## Storage Types

### Local Storage
Disks physically inside the ESXi host.

```
┌─────────────────────────────┐
│        ESXi Host            │
│                             │
│  ┌───────────────────────┐  │
│  │    Local Disks        │  │
│  │  [SSD] [SSD] [HDD]    │  │
│  │                       │  │
│  │  Datastore: local-ds  │  │
│  │  VMs: VM1, VM2        │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

**Pros:**
- Fast (no network latency)
- Simple
- Cheap

**Cons:**
- Not shared (no vMotion, no HA)
- Host dies = VMs gone
- Limited capacity

**Use case:** Lab environments, standalone hosts, temporary VMs.

### Shared Storage (SAN/NAS)
External storage accessible by multiple hosts.

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Host 1  │  │ Host 2  │  │ Host 3  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  │
          ┌───────┴───────┐
          │ Storage Array │
          │               │
          │  Datastore1   │
          │  Datastore2   │
          └───────────────┘
```

**Pros:**
- Shared access (vMotion, HA, DRS work)
- Centralized management
- Better redundancy
- Snapshots, replication at storage level

**Cons:**
- Expensive
- Complex
- Network dependency

**Use case:** Production environments. This is what you'll use.

---

## Storage Protocols

### Fibre Channel (FC)

**What:** Dedicated storage network using fiber optic cables.

**Components:**
- HBA (Host Bus Adapter) in server
- FC switches
- Storage array with FC ports

**Characteristics:**
- Very fast (16/32 Gbps)
- Very reliable
- Very expensive
- Requires separate infrastructure

```
ESXi Host                    Storage Array
┌─────────┐                  ┌─────────────┐
│   HBA   │──FC Switch──────│   FC Ports  │
└─────────┘                  └─────────────┘
```

### iSCSI

**What:** Block storage over regular Ethernet network.

**Components:**
- Software initiator (built into ESXi) or hardware iSCSI HBA
- Regular network switches
- Storage array with iSCSI ports

**Characteristics:**
- Uses existing network infrastructure
- Cheaper than FC
- Good performance with 10/25 GbE
- More CPU overhead (software initiator)

```
ESXi Host                    Storage Array
┌─────────┐                  ┌─────────────┐
│  vmnic  │──Ethernet───────│ iSCSI Ports │
└─────────┘                  └─────────────┘
```

**iSCSI Terminology:**
- **Initiator**: The client (ESXi host)
- **Target**: The storage array
- **LUN**: Logical Unit Number (a disk presented by storage)
- **IQN**: iSCSI Qualified Name (unique identifier)

### NFS (Network File System)

**What:** File-based storage over Ethernet.

**Components:**
- VMkernel port on ESXi
- NFS server (storage array or Linux server)

**Characteristics:**
- Easy to set up
- Uses existing network
- Good for many workloads
- No VMFS formatting needed

```
ESXi Host                    NFS Server
┌─────────┐                  ┌─────────────┐
│  vmk    │──Ethernet───────│  /exports   │
└─────────┘                  └─────────────┘
```

### vSAN (Virtual SAN)

**What:** VMware's software-defined storage. Uses local disks across hosts to create shared storage.

```
┌─────────────────────────────────────────────────────────┐
│                      vSAN Cluster                        │
│                                                          │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐         │
│  │ Host 1  │      │ Host 2  │      │ Host 3  │         │
│  │[SSD+HDD]│◄────►│[SSD+HDD]│◄────►│[SSD+HDD]│         │
│  └─────────┘      └─────────┘      └─────────┘         │
│                                                          │
│  Local disks combined into distributed datastore         │
└─────────────────────────────────────────────────────────┘
```

**Characteristics:**
- No external storage array needed
- Scales with hosts
- Built-in redundancy
- Requires specific hardware
- Licensing cost

---

## Datastores

A **datastore** is how ESXi presents storage to you. It's a container for VM files.

### VMFS (Virtual Machine File System)

VMware's clustered file system for block storage (FC, iSCSI, local).

**Features:**
- Multiple hosts can access simultaneously
- Supports large files (VMs)
- Locking mechanism prevents corruption

**Versions:**
- VMFS 5: Older, 2 TB max file size
- VMFS 6: Current, 62 TB max file size

### NFS Datastore

When you mount NFS storage, it becomes a datastore. No VMFS needed.

### vSAN Datastore

Automatically created when you enable vSAN on a cluster.

---

## Storage Concepts

### LUN (Logical Unit Number)

A chunk of storage presented by the array to ESXi.

```
Storage Array
┌─────────────────────────────┐
│  Physical Disks (100 TB)    │
│                             │
│  ┌─────┐ ┌─────┐ ┌─────┐   │
│  │LUN 1│ │LUN 2│ │LUN 3│   │
│  │10 TB│ │20 TB│ │5 TB │   │
│  └─────┘ └─────┘ └─────┘   │
└─────────────────────────────┘
```

### Multipathing

Multiple paths from host to storage for redundancy and performance.

```
ESXi Host                    Storage Array
┌─────────┐                  ┌─────────────┐
│  HBA 1  │────Path A───────│             │
│         │                  │    LUN      │
│  HBA 2  │────Path B───────│             │
└─────────┘                  └─────────────┘
```

**Path policies:**
- **Fixed**: Always use preferred path
- **Round Robin**: Alternate between paths (load balancing)
- **MRU (Most Recently Used)**: Use current path until it fails

### Thin vs Thick Provisioning

**Thin:**
- Disk file grows as data is written
- Saves space
- Risk: Datastore can run out of space

**Thick Lazy Zeroed:**
- Full space allocated immediately
- Zeros written on first write
- Faster to create

**Thick Eager Zeroed:**
- Full space allocated and zeroed immediately
- Slowest to create
- Best performance (required for some features)

### Storage DRS

Like DRS for compute, but for storage. Automatically balances VMs across datastores.

---

## Networking: How VMs Communicate

VMware networking is **software-defined**. Physical NICs connect to virtual switches, which connect to VMs.

---

## Networking Components

### Physical NIC (vmnic)

The actual network adapter in the server.

```bash
# List physical NICs
esxcli network nic list
```

Output:
```
Name    PCI Device    Driver    Speed    Duplex
vmnic0  0000:01:00.0  ixgbe     10000    Full
vmnic1  0000:01:00.1  ixgbe     10000    Full
```

### Virtual Switch (vSwitch)

Software switch inside ESXi. Two types:

**Standard vSwitch (vSS):**
- Configured per-host
- Simple
- No central management

**Distributed vSwitch (vDS):**
- Configured in vCenter
- Spans multiple hosts
- More features
- Requires Enterprise Plus license

### Port Group

A label for network traffic. VMs connect to port groups.

```
vSwitch0
├── Port Group: "VM Network" (VLAN 100)
│       └── VM1, VM2, VM3
├── Port Group: "Management" (VLAN 10)
│       └── VMkernel (vmk0)
└── Port Group: "Build Network" (VLAN 200)
        └── jenkins-agent-01, jenkins-agent-02
```

### VMkernel Port (vmk)

Special port for ESXi itself (not VMs).

| VMkernel Service | Purpose |
|------------------|---------|
| Management | vCenter communication, SSH, web UI |
| vMotion | Live VM migration |
| vSAN | vSAN traffic |
| NFS | NFS storage traffic |
| iSCSI | iSCSI storage traffic |
| Fault Tolerance | FT logging |

### Uplink

Connection from vSwitch to physical NIC.

```
┌─────────────────────────────────────────┐
│              vSwitch0                    │
│                                          │
│  ┌──────────┐  ┌──────────┐             │
│  │Port Group│  │Port Group│             │
│  │"VM Net"  │  │"Mgmt"    │             │
│  └────┬─────┘  └────┬─────┘             │
│       │             │                    │
│  ┌────┴─────────────┴────┐              │
│  │       Uplinks         │              │
│  │  vmnic0     vmnic1    │              │
│  └────┬──────────┬───────┘              │
└───────┼──────────┼──────────────────────┘
        │          │
   Physical    Physical
   Switch      Switch
```

---

## Network Architecture

### Standard vSwitch

```
┌─────────────────────────────────────────────────────────────┐
│                        ESXi Host                             │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    vSwitch0                             │ │
│  │                                                         │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │ │
│  │  │ Port Group  │  │ Port Group  │  │ VMkernel    │    │ │
│  │  │ "VM Network"│  │ "vMotion"   │  │ vmk0 (Mgmt) │    │ │
│  │  │ VLAN 100    │  │ VLAN 200    │  │ VLAN 10     │    │ │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │ │
│  │         │                │                │            │ │
│  │  ┌──────┴────────────────┴────────────────┴──────┐    │ │
│  │  │              Uplinks: vmnic0, vmnic1          │    │ │
│  │  └──────────────────────┬────────────────────────┘    │ │
│  └─────────────────────────┼────────────────────────────┘ │
│                            │                               │
└────────────────────────────┼───────────────────────────────┘
                             │
                    Physical Network
```

### Distributed vSwitch

```
┌─────────────────────────────────────────────────────────────┐
│                        vCenter                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Distributed vSwitch (dvSwitch)             │ │
│  │                                                         │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │ │
│  │  │ dvPort Group│  │ dvPort Group│  │ dvPort Group│    │ │
│  │  │ "Production"│  │ "vMotion"   │  │ "Management"│    │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘    │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
   ┌─────────┐          ┌─────────┐          ┌─────────┐
   │ Host 1  │          │ Host 2  │          │ Host 3  │
   │ vmnic0  │          │ vmnic0  │          │ vmnic0  │
   │ vmnic1  │          │ vmnic1  │          │ vmnic1  │
   └─────────┘          └─────────┘          └─────────┘
```

**dvSwitch advantages:**
- Central configuration
- Consistent across hosts
- Network I/O Control
- Port mirroring
- NetFlow

---

## VLANs in VMware

VLANs separate network traffic. Configure on port groups.

| VLAN ID | Behavior |
|---------|----------|
| 0 | No VLAN tagging |
| 1-4094 | Specific VLAN |
| 4095 | Trunk (all VLANs passed to VM) |

**Example setup:**
```
Port Group: "Production"     VLAN: 100
Port Group: "Development"    VLAN: 200
Port Group: "Build"          VLAN: 300
Port Group: "Management"     VLAN: 10
```

Physical switch ports must be configured as trunks to carry multiple VLANs.

---

## NIC Teaming

Combine multiple NICs for redundancy and bandwidth.

### Teaming Policies

| Policy | Description |
|--------|-------------|
| **Route based on originating port** | Each VM uses one NIC consistently |
| **Route based on source MAC** | Traffic distributed by MAC address |
| **Route based on IP hash** | Traffic distributed by IP (requires switch config) |
| **Explicit failover order** | Active/standby configuration |

### Failover Detection

| Method | Description |
|--------|-------------|
| **Link Status Only** | Detect cable disconnect |
| **Beacon Probing** | Send probes to detect upstream failures |

---

## Network Best Practices

### Separate Traffic Types

```
vSwitch0 (Management)
├── vmk0: Management
└── Uplinks: vmnic0, vmnic1

vSwitch1 (vMotion)
├── vmk1: vMotion
└── Uplinks: vmnic2, vmnic3

vSwitch2 (VM Traffic)
├── Port Groups for VMs
└── Uplinks: vmnic4, vmnic5

vSwitch3 (Storage)
├── vmk2: iSCSI/NFS
└── Uplinks: vmnic6, vmnic7
```

### Redundancy

- Minimum 2 NICs per vSwitch
- Use NIC teaming
- Enable beacon probing for better failure detection

### Performance

- Use 10 GbE or faster for production
- Separate storage traffic from VM traffic
- Use jumbo frames for storage (MTU 9000)

---

## Common Network Issues

### VMs Can't Reach Network

**Check:**
1. Port group VLAN correct?
2. Physical switch trunk configured?
3. VM connected to right port group?
4. VM has IP address?
5. Firewall blocking?

### vMotion Fails

**Check:**
1. vMotion VMkernel exists on both hosts?
2. Same network/VLAN?
3. vMotion enabled on VMkernel?
4. Firewall allowing vMotion ports?

### Slow Network Performance

**Check:**
1. NIC speed/duplex (should be auto or 10G full)
2. Packet drops? (esxtop)
3. Overloaded uplinks?
4. Jumbo frames mismatch?

---

## Useful Commands

```bash
# List vSwitches
esxcli network vswitch standard list

# List port groups
esxcli network vswitch standard portgroup list

# List VMkernel interfaces
esxcli network ip interface list

# Check NIC status
esxcli network nic list

# Test network connectivity
vmkping <ip>

# Check network stats
esxtop (press 'n' for network)
```

---

## What's Next?

Next file: VMware for Build Infrastructure—putting it all together for Jenkins and CI/CD.
