# Virtual Machines and Templates

## What is a Virtual Machine?

A VM is a **software computer**. It has:
- CPU (virtual, called vCPU)
- RAM (virtual)
- Disk (files on storage)
- Network adapter (virtual)
- BIOS/UEFI (virtual)

The guest OS inside the VM has no idea it's not running on real hardware. It thinks it's a physical machine.

---

## VM Components

### Virtual Hardware

```
┌─────────────────────────────────────────────────────────────┐
│                    Virtual Machine                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Guest OS                            │   │
│  │              (Linux, Windows, etc.)                   │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                 Virtual Hardware                      │   │
│  │                                                       │   │
│  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐     │   │
│  │  │ vCPU   │  │ vRAM   │  │ vDisk  │  │ vNIC   │     │   │
│  │  │ (4)    │  │ (8 GB) │  │(100 GB)│  │(VMXNET3)│    │   │
│  │  └────────┘  └────────┘  └────────┘  └────────┘     │   │
│  │                                                       │   │
│  │  ┌────────┐  ┌────────┐  ┌────────┐                 │   │
│  │  │ SCSI   │  │ USB    │  │ CD/DVD │                 │   │
│  │  │Controller│ │Controller│ │ Drive │                │   │
│  │  └────────┘  └────────┘  └────────┘                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### VM Files

Every VM is a folder with these files:

| File | Purpose |
|------|---------|
| `vm.vmx` | Configuration file (text, editable) |
| `vm.vmdk` | Disk descriptor (small text file) |
| `vm-flat.vmdk` | Actual disk data (big binary file) |
| `vm.nvram` | BIOS/UEFI settings |
| `vm.vmsd` | Snapshot metadata |
| `vm-000001.vmdk` | Snapshot delta disk |
| `vm.log` | VM log file |
| `vm.vswp` | Swap file (when VM is running) |

**Key insight:** Want to back up a VM? Copy the folder. Want to move a VM? Copy the folder. It's that simple (mostly).

---

## Creating a VM

### Method 1: From Scratch

1. Right-click folder/host → New Virtual Machine
2. Choose "Create a new virtual machine"
3. Configure:
   - Name
   - Folder location
   - Compute resource (host/cluster)
   - Storage (datastore)
   - Compatibility (hardware version)
   - Guest OS type
   - Hardware (CPU, RAM, disk, network)
4. Finish
5. Mount ISO
6. Power on
7. Install OS manually

**When to use:** Rarely. Too slow for production.

### Method 2: From Template (The Right Way)

1. Right-click template → New VM from This Template
2. Configure:
   - Name
   - Folder
   - Compute resource
   - Storage
   - Customization spec (optional)
3. Finish

**When to use:** Always. This is how you deploy VMs at scale.

### Method 3: Clone Existing VM

1. Right-click VM → Clone → Clone to Virtual Machine
2. Choose:
   - Full clone (independent copy)
   - Linked clone (shares base disk)
3. Configure location and resources
4. Finish

**When to use:** Quick one-off copies, testing.

---

## VM Hardware Versions

Every VM has a hardware version that determines available features.

| Hardware Version | vSphere Version | Key Features |
|------------------|-----------------|--------------|
| 19 | vSphere 7.0 U2 | 768 GB RAM, 256 vCPUs |
| 20 | vSphere 8.0 | Watchdog timer, NVMe 1.3 |
| 21 | vSphere 8.0 U2 | Latest features |

**Rule:** Use the latest version your environment supports, but don't upgrade unnecessarily. Higher versions can't run on older hosts.

---

## VMware Tools

**Critical component.** Install it in every VM.

### What VMware Tools Does:
- Better graphics drivers
- Mouse integration
- Time sync with host
- Graceful shutdown (without it, only hard power off)
- Heartbeat monitoring
- Copy/paste between VM and host
- Shared folders
- Performance optimization

### Installing VMware Tools:

**Linux:**
```bash
# Mount the CD
mount /dev/cdrom /mnt

# Extract
tar -xzf /mnt/VMwareTools-*.tar.gz -C /tmp

# Install
cd /tmp/vmware-tools-distrib
./vmware-install.pl

# Or use open-vm-tools (better)
apt install open-vm-tools  # Debian/Ubuntu
yum install open-vm-tools  # RHEL/CentOS
```

**Windows:**
1. VM → Guest → Install VMware Tools
2. Run installer from CD drive
3. Reboot

### open-vm-tools vs VMware Tools
- **open-vm-tools**: Open source, maintained by VMware, included in most Linux distros
- **VMware Tools**: Proprietary, from VMware ISO

**Use open-vm-tools for Linux.** It's better maintained and easier to update.

---

## VM Resource Configuration

### CPU

| Setting | Meaning |
|---------|---------|
| **vCPUs** | Number of virtual processors |
| **Cores per Socket** | How vCPUs are presented (licensing implications) |
| **Reservation** | Guaranteed CPU (MHz) |
| **Limit** | Maximum CPU (MHz) |
| **Shares** | Priority relative to other VMs |

**Example:**
- 4 vCPUs, 2 cores per socket = 2 sockets × 2 cores (Windows sees 2 processors)
- 4 vCPUs, 1 core per socket = 4 sockets × 1 core (Windows sees 4 processors)

**Why it matters:** Some software licenses per socket. Configure accordingly.

### Memory

| Setting | Meaning |
|---------|---------|
| **RAM** | Total memory allocated |
| **Reservation** | Guaranteed memory (MB) |
| **Limit** | Maximum memory (MB) |
| **Shares** | Priority relative to other VMs |

**Memory Overcommit:**
If you allocate more RAM to VMs than the host has:
1. VMware uses **ballooning** (reclaims unused memory)
2. Then **compression** (compresses memory pages)
3. Then **swapping** (writes to disk - SLOW)

**Rule:** Don't overcommit memory heavily. Swapping kills performance.

### Disk

| Setting | Meaning |
|---------|---------|
| **Thick Provision Lazy Zeroed** | Allocates space immediately, zeros on first write |
| **Thick Provision Eager Zeroed** | Allocates and zeros immediately (slower create, faster runtime) |
| **Thin Provision** | Allocates space on demand (saves space, risk of running out) |

**For build agents:** Thin provision is fine. They're temporary.
**For databases:** Thick eager zeroed. Performance matters.

### Network Adapters

| Adapter Type | Use Case |
|--------------|----------|
| **E1000** | Legacy, compatible, slow |
| **E1000E** | Better E1000, still legacy |
| **VMXNET3** | Best performance, requires VMware Tools |

**Always use VMXNET3** unless you have compatibility issues.

---

## Snapshots

A snapshot captures VM state at a point in time.

### What's Captured:
- Disk state (delta file created)
- Memory state (optional)
- VM settings

### What Happens:

```
Before snapshot:
vm-flat.vmdk (100 GB, all writes go here)

After snapshot:
vm-flat.vmdk (100 GB, frozen, read-only)
vm-000001.vmdk (delta, new writes go here)

After another snapshot:
vm-flat.vmdk (frozen)
vm-000001.vmdk (frozen)
vm-000002.vmdk (delta, new writes go here)
```

### Snapshot Operations:

| Operation | What It Does |
|-----------|--------------|
| **Take Snapshot** | Create new snapshot |
| **Revert to Snapshot** | Go back to that point in time |
| **Delete Snapshot** | Merge delta into parent (commits changes) |
| **Delete All Snapshots** | Merge everything into base disk |

### Snapshot Warnings:

**SNAPSHOTS ARE NOT BACKUPS.**

Problems with long-running snapshots:
1. Delta files grow continuously
2. Performance degrades
3. Snapshot chain can break
4. Consolidation can fail

**Rule:** Snapshots are for short-term use only. Hours, not days. Never weeks.

---

## Templates

A template is a **frozen VM** used to create new VMs.

### Creating a Template:

**Method 1: Convert VM to Template**
1. Shut down VM
2. Right-click → Template → Convert to Template

VM becomes a template. Can't power it on anymore.

**Method 2: Clone VM to Template**
1. Right-click VM → Clone → Clone to Template
2. Original VM remains usable

### Template Best Practices:

1. **Start with minimal install**
2. **Install VMware Tools / open-vm-tools**
3. **Update OS and packages**
4. **Configure common settings:**
   - SSH keys
   - Base users
   - Monitoring agents
   - Security hardening
5. **Generalize the OS:**
   - Linux: Remove `/etc/machine-id`, clear logs
   - Windows: Run Sysprep
6. **Document what's in the template**
7. **Version your templates** (ubuntu-22.04-v1, ubuntu-22.04-v2)

### Customization Specifications

When deploying from template, you can customize:
- Hostname
- Network settings (IP, DNS)
- Domain join
- License key
- Run scripts

**Linux customization requires:**
- Perl installed
- open-vm-tools or VMware Tools

**Windows customization requires:**
- VMware Tools
- Sysprep answer file (for domain join, etc.)

---

## VM Lifecycle for Build Agents

Typical workflow:

```
1. Create template "jenkins-agent-rhel9"
   - RHEL 9 minimal
   - Java installed
   - Jenkins agent JAR
   - Build tools (Maven, Gradle, etc.)
   - open-vm-tools

2. When build capacity needed:
   - Clone from template
   - Customize (hostname, IP)
   - Power on
   - Register with Jenkins

3. During build:
   - VM runs build jobs
   - Isolated from other builds

4. After build (options):
   a. Reuse VM for next build
   b. Destroy VM, create fresh one
   c. Revert to snapshot (clean state)

5. Periodically:
   - Update template with patches
   - Replace old agents with new ones
```

---

## OVF/OVA

### OVF (Open Virtualization Format)
A standard format for packaging VMs. Contains:
- `.ovf` - XML descriptor
- `.vmdk` - Disk files
- `.mf` - Manifest (checksums)

### OVA (Open Virtual Appliance)
Single file containing OVF package (tar archive).

### Use Cases:
- Distributing pre-built VMs
- Importing vendor appliances
- Exporting VMs for backup/migration

### Commands:
```bash
# Export VM to OVA (using govc)
govc export.ovf -vm my-vm /path/to/export/

# Import OVA
govc import.ova -name new-vm /path/to/file.ova
```

---

## What's Next?

Next file: Clusters and High Availability—keeping your infrastructure running.
