# ESXi Hypervisor: The Foundation

## What is ESXi?

ESXi is VMware's **bare-metal hypervisor**. It's a stripped-down, purpose-built operating system that does ONE thing: run virtual machines.

It's not Linux. It's not Windows. It's VMware's own thing, though it has some Linux heritage.

---

## How ESXi Gets Installed

1. Boot server from ESXi ISO
2. Follow installer prompts
3. Set root password
4. Configure management network IP
5. Reboot
6. Done

That's it. The entire OS is about 150 MB. It boots from:
- USB drive
- SD card
- Local disk
- SAN boot

**Most production environments boot ESXi from USB or SD card** to save local disk space for VM storage.

---

## ESXi Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Virtual Machines                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │  VM 1   │  │  VM 2   │  │  VM 3   │  │  VM 4   │        │
│  │ (Linux) │  │(Windows)│  │ (Linux) │  │ (Linux) │        │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘        │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                        VMkernel                              │
│         (ESXi's core - manages everything)                   │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ CPU      │  │ Memory   │  │ Storage  │  │ Network  │    │
│  │Scheduler │  │ Manager  │  │ Stack    │  │ Stack    │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                    Physical Hardware                         │
│     CPU        RAM        Disk        NIC        HBA        │
└─────────────────────────────────────────────────────────────┘
```

---

## Accessing ESXi

### Direct Console (DCUI)
The text-based interface you see on the physical server's monitor.

Used for:
- Initial network configuration
- Troubleshooting when network is down
- Resetting root password

### ESXi Host Client
Web interface at `https://<esxi-ip>/ui`

Used for:
- Managing a single host
- Quick tasks when vCenter is down
- Testing

### SSH
Disabled by default. Enable when needed for troubleshooting.

```bash
ssh root@<esxi-ip>
```

### vCenter
The proper way to manage ESXi in production. Don't manage hosts directly unless you have to.

---

## Key ESXi Concepts

### VMkernel
The core of ESXi. It's the actual hypervisor code that:
- Schedules CPU time for VMs
- Manages memory allocation
- Handles storage I/O
- Manages network traffic

### VMkernel Ports (vmk)
Special network interfaces for ESXi itself (not VMs).

| Port Type | Purpose |
|-----------|---------|
| **Management** | vCenter communication, web UI, SSH |
| **vMotion** | Live VM migration traffic |
| **vSAN** | VMware's software-defined storage |
| **NFS** | Network file system storage |
| **iSCSI** | Block storage protocol |

### Datastores
Where VM files live. A datastore is a storage container that ESXi presents to you.

Types:
- **VMFS** - VMware's clustered file system on local/SAN storage
- **NFS** - Network file share
- **vSAN** - Distributed storage across hosts

### Resource Pools
Logical containers to group VMs and control their resource allocation.

```
ESXi Host (64 GB RAM, 32 cores)
    │
    ├── Resource Pool: Production (32 GB, 16 cores)
    │       ├── VM: prod-app-01
    │       └── VM: prod-db-01
    │
    └── Resource Pool: Development (32 GB, 16 cores)
            ├── VM: dev-app-01
            └── VM: dev-app-02
```

---

## VM Files on ESXi

Every VM is a folder containing files:

```
/vmfs/volumes/datastore1/my-vm/
    ├── my-vm.vmx          # VM configuration file
    ├── my-vm.vmdk         # Virtual disk descriptor
    ├── my-vm-flat.vmdk    # Actual disk data (the big file)
    ├── my-vm.nvram        # BIOS/UEFI settings
    ├── my-vm.vmsd         # Snapshot metadata
    ├── my-vm-000001.vmdk  # Snapshot delta disk (if snapshot exists)
    └── my-vm.log          # VM log file
```

**Key insight:** A VM is just files. You can copy these files to back up a VM. You can move them to migrate a VM.

---

## ESXi Shell Commands You Should Know

Enable SSH first, then:

```bash
# List all VMs
vim-cmd vmsvc/getallvms

# Get VM power state
vim-cmd vmsvc/power.getstate <vmid>

# Power on VM
vim-cmd vmsvc/power.on <vmid>

# Power off VM (hard)
vim-cmd vmsvc/power.off <vmid>

# Shutdown VM (graceful, needs VMware Tools)
vim-cmd vmsvc/power.shutdown <vmid>

# List datastores
esxcli storage filesystem list

# List network adapters
esxcli network nic list

# List virtual switches
esxcli network vswitch standard list

# Check ESXi version
vmware -v

# List running processes
esxtop
```

---

## ESXi Networking Basics

### Virtual Switch (vSwitch)
Software switch inside ESXi. Connects VMs to physical network.

```
Physical NIC (vmnic0)
        │
        ▼
┌─────────────────────────────────┐
│      vSwitch0                   │
│  ┌─────────┐  ┌─────────┐      │
│  │Port     │  │Port     │      │
│  │Group:   │  │Group:   │      │
│  │VM       │  │Mgmt     │      │
│  │Network  │  │Network  │      │
│  └────┬────┘  └────┬────┘      │
└───────┼────────────┼───────────┘
        │            │
        ▼            ▼
    VM NICs      VMkernel
                 (vmk0)
```

### Port Group
A label/tag for network traffic. VMs connect to port groups, not directly to vSwitches.

### Distributed vSwitch (dvSwitch)
vSwitch managed by vCenter, spans multiple hosts. More features, more complexity.

---

## ESXi Storage Basics

### Local Storage
Disks inside the physical server. Fast, but not shared.

### Shared Storage (SAN/NAS)
External storage accessible by multiple hosts. Required for:
- vMotion
- HA
- DRS

### Storage Protocols

| Protocol | Type | Notes |
|----------|------|-------|
| **Fibre Channel** | Block | Fast, expensive, requires HBA |
| **iSCSI** | Block | Uses regular network, cheaper |
| **NFS** | File | Easy to set up, good performance |
| **vSAN** | Distributed | Uses local disks across hosts |

---

## Common ESXi Problems

### 1. Host Disconnected from vCenter
**Symptoms:** vCenter shows host as "Not Responding"
**Causes:**
- Network issue
- vCenter service problem
- Host overloaded

**Fix:**
- Check network connectivity
- SSH to host, check if it's responsive
- Check vCenter logs

### 2. VM Won't Power On
**Symptoms:** Error when starting VM
**Common causes:**
- Not enough resources
- Disk locked by another process
- Snapshot issues

**Fix:**
- Check host resources
- Check for stale lock files
- Consolidate snapshots

### 3. Purple Screen of Death (PSOD)
**Symptoms:** Host crashes, purple screen
**Causes:**
- Hardware failure
- Driver bug
- Kernel panic

**Fix:**
- Collect logs
- Check hardware
- Contact VMware support

### 4. Storage Latency
**Symptoms:** VMs slow, high disk latency
**Causes:**
- Storage overloaded
- Network congestion (iSCSI/NFS)
- Disk contention

**Fix:**
- Check storage array
- Check network
- Spread VMs across datastores

---

## ESXi Best Practices

1. **Always use vCenter** - Don't manage hosts directly in production
2. **Keep ESXi patched** - Security vulnerabilities are real
3. **Use NTP** - Time sync is critical for logs and vMotion
4. **Disable SSH when not needed** - Security
5. **Monitor with alarms** - Know before users complain
6. **Document your config** - Future you will thank present you
7. **Test before production** - Especially patches and upgrades

---

## What's Next?

Next file: vCenter Server—the brain of your VMware environment.
