# vCenter Server: The Management Brain

## What is vCenter?

vCenter Server is the **centralized management platform** for VMware environments. Without it, you'd have to log into each ESXi host individually. With 50 hosts, that's insanity.

vCenter gives you:
- Single pane of glass for all hosts and VMs
- Advanced features (vMotion, DRS, HA)
- API for automation
- Role-based access control
- Monitoring and alerting

---

## vCenter Deployment Options

### vCenter Server Appliance (VCSA)
A pre-built Linux-based virtual machine. **This is what everyone uses now.**

- Photon OS (VMware's Linux distro)
- Embedded PostgreSQL database
- Web-based management

### Windows-based vCenter
**Deprecated.** Don't use it. VMware killed it.

---

## vCenter Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    vCenter Server Appliance                  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   vSphere Client                      │   │
│  │              (Web UI - HTML5)                         │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              vCenter Server Services                  │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐     │   │
│  │  │ Inventory  │  │    API     │  │  Alarms    │     │   │
│  │  │  Service   │  │  Service   │  │  Service   │     │   │
│  │  └────────────┘  └────────────┘  └────────────┘     │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐     │   │
│  │  │    DRS     │  │     HA     │  │  vMotion   │     │   │
│  │  │  Service   │  │  Service   │  │  Service   │     │   │
│  │  └────────────┘  └────────────┘  └────────────┘     │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              PostgreSQL Database                      │   │
│  │         (Stores all config, stats, events)            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
       ESXi Host 1     ESXi Host 2     ESXi Host 3
```

---

## vCenter Hierarchy

Understanding this hierarchy is critical:

```
vCenter Server
    │
    └── Datacenter (logical container)
            │
            ├── Cluster (group of hosts)
            │       │
            │       ├── ESXi Host 1
            │       │       ├── VM 1
            │       │       └── VM 2
            │       │
            │       └── ESXi Host 2
            │               ├── VM 3
            │               └── VM 4
            │
            ├── Standalone Host (not in cluster)
            │       └── VM 5
            │
            ├── VM Folder (organizational)
            │       ├── VM 6
            │       └── VM 7
            │
            ├── Template Folder
            │       ├── ubuntu-22.04-template
            │       └── rhel-9-template
            │
            └── Resource Pool
                    └── VM 8
```

### Datacenter
Logical boundary. Contains hosts, clusters, VMs, networks, storage.

### Cluster
Group of ESXi hosts that share resources. Required for:
- HA (High Availability)
- DRS (Distributed Resource Scheduler)
- vSAN

### Folders
Just for organization. No functional impact.

---

## Accessing vCenter

### vSphere Client (Web)
```
https://<vcenter-fqdn>/ui
```
This is the main interface. HTML5-based.

### vSphere API
REST API at:
```
https://<vcenter-fqdn>/api
```

### PowerCLI
```powershell
Connect-VIServer -Server vcenter.example.com
Get-VM
```

### govc
```bash
export GOVC_URL=vcenter.example.com
export GOVC_USERNAME=administrator@vsphere.local
export GOVC_PASSWORD=secret
govc ls
```

---

## Key vCenter Features

### 1. vMotion (Live Migration)

Move running VM from one host to another. Zero downtime.

**Requirements:**
- Shared storage (or use Storage vMotion)
- Same CPU family (or enable EVC)
- vMotion network configured
- Sufficient resources on target

**Use cases:**
- Host maintenance
- Load balancing
- Hardware upgrades

```
Before vMotion:
Host A: [VM1] [VM2] [VM3]
Host B: [VM4] [VM5]

vMotion VM3 to Host B...

After vMotion:
Host A: [VM1] [VM2]
Host B: [VM4] [VM5] [VM3]
```

### 2. Storage vMotion

Move VM's disk files between datastores while VM runs.

**Use cases:**
- Storage maintenance
- Rebalancing storage
- Migrating to faster storage

### 3. DRS (Distributed Resource Scheduler)

Automatically balances VMs across hosts in a cluster.

**How it works:**
1. DRS monitors CPU and memory usage
2. Calculates optimal VM placement
3. Recommends or automatically migrates VMs

**Automation levels:**
- **Manual**: Shows recommendations, you approve
- **Partially Automated**: Initial placement automatic, migrations manual
- **Fully Automated**: Everything automatic

### 4. HA (High Availability)

Restarts VMs on surviving hosts when a host fails.

**How it works:**
1. Hosts send heartbeats to each other
2. Host stops sending heartbeats = presumed dead
3. HA restarts that host's VMs on other hosts

**Important:** HA is NOT live migration. VMs restart. There IS downtime.

```
Normal state:
Host A: [VM1] [VM2]    ← Host A dies
Host B: [VM3] [VM4]

After HA:
Host A: DEAD
Host B: [VM3] [VM4] [VM1] [VM2]  ← VMs restarted here
```

### 5. Templates

A frozen VM used as a source for cloning.

**Workflow:**
1. Create VM
2. Install OS
3. Configure everything
4. Install VMware Tools
5. Generalize (remove unique identifiers)
6. Convert to template

**Cloning from template:**
- Full clone: Independent copy
- Linked clone: Shares base disk, only stores differences

### 6. Content Library

Central repository for templates, ISOs, scripts.

**Benefits:**
- Single source of truth
- Sync across vCenters
- Version control for templates

---

## vCenter Permissions

### Built-in Roles

| Role | Access Level |
|------|--------------|
| **Administrator** | Full access to everything |
| **Read-Only** | View only, no changes |
| **Virtual Machine Power User** | VM operations, no host access |
| **Virtual Machine User** | Basic VM interaction |
| **No Access** | Blocked |

### Permission Inheritance

Permissions flow down the hierarchy:

```
Datacenter (User A: Admin)
    │
    └── Cluster (inherits: User A: Admin)
            │
            └── Host (inherits: User A: Admin)
                    │
                    └── VM (inherits: User A: Admin)
```

You can break inheritance and set different permissions at any level.

### Best Practice
- Use Active Directory/LDAP integration
- Create custom roles for specific needs
- Follow principle of least privilege

---

## vCenter Monitoring

### Alarms
Automated alerts based on conditions.

**Examples:**
- VM CPU usage > 90% for 5 minutes
- Host memory usage > 95%
- Datastore free space < 10%

**Actions:**
- Send email
- Send SNMP trap
- Run script

### Performance Charts
Historical graphs for:
- CPU
- Memory
- Disk I/O
- Network I/O

### Tasks and Events
Audit log of everything that happens:
- Who did what
- When
- Success or failure

---

## vCenter Backup

**Critical:** vCenter database contains ALL your configuration.

### What to back up:
1. VCSA itself (VM backup)
2. vCenter database (built-in backup)
3. SSL certificates
4. Configuration files

### Built-in backup:
```
vCenter → Administration → Backup
```
Supports:
- FTP
- FTPS
- SCP
- HTTP/HTTPS

### Recovery:
If vCenter dies:
1. Deploy new VCSA
2. Restore from backup
3. Reconnect hosts (they keep running without vCenter)

**Important:** VMs keep running even if vCenter is down. You just can't manage them centrally.

---

## vCenter Sizing

| Deployment Size | Hosts | VMs | VCSA Size |
|-----------------|-------|-----|-----------|
| Tiny | Up to 10 | Up to 100 | 2 vCPU, 12 GB RAM |
| Small | Up to 100 | Up to 1,000 | 4 vCPU, 19 GB RAM |
| Medium | Up to 400 | Up to 4,000 | 8 vCPU, 28 GB RAM |
| Large | Up to 800 | Up to 8,000 | 16 vCPU, 37 GB RAM |
| X-Large | Up to 2,000 | Up to 35,000 | 24 vCPU, 58 GB RAM |

---

## Common vCenter Problems

### 1. vCenter Services Won't Start
**Check:**
```bash
# SSH to VCSA
service-control --status --all
```
**Common causes:**
- Database corruption
- Disk full
- Certificate expired

### 2. Hosts Disconnected
**Check:**
- Network connectivity
- DNS resolution
- Firewall rules
- Host agent (vpxa)

### 3. Slow Web Client
**Causes:**
- Undersized VCSA
- Too many objects
- Browser issues

**Fix:**
- Clear browser cache
- Increase VCSA resources
- Check database performance

### 4. Login Failures
**Check:**
- SSO service status
- AD/LDAP connectivity
- Certificate validity
- Time sync (critical!)

---

## vCenter CLI (VCSA)

SSH to VCSA and use these:

```bash
# Check all services
service-control --status --all

# Start all services
service-control --start --all

# Stop all services
service-control --stop --all

# Check disk space
df -h

# Check database
/opt/vmware/vpostgres/current/bin/psql -U postgres -d VCDB -c "SELECT version();"

# Tail logs
tail -f /var/log/vmware/vpxd/vpxd.log
```

---

## What's Next?

Next file: Virtual Machines and Templates—the actual workloads you'll manage.
