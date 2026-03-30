# Clusters and High Availability

## What is a Cluster?

A cluster is a **group of ESXi hosts** managed together as a single compute resource.

```
┌─────────────────────────────────────────────────────────────┐
│                         Cluster                              │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  ESXi Host  │  │  ESXi Host  │  │  ESXi Host  │         │
│  │     #1      │  │     #2      │  │     #3      │         │
│  │             │  │             │  │             │         │
│  │  [VM1][VM2] │  │  [VM3][VM4] │  │  [VM5][VM6] │         │
│  │  [VM7]      │  │  [VM8][VM9] │  │  [VM10]     │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                              │
│  Shared Features:                                            │
│  - vMotion between hosts                                     │
│  - DRS (load balancing)                                      │
│  - HA (failover)                                             │
│  - Shared storage access                                     │
└─────────────────────────────────────────────────────────────┘
```

Without a cluster, each host is an island. With a cluster, hosts work together.

---

## Why Clusters Matter

| Without Cluster | With Cluster |
|-----------------|--------------|
| Host dies = VMs dead until manual intervention | Host dies = VMs restart automatically on other hosts |
| Can't move running VMs between hosts | vMotion moves VMs live |
| Manual load balancing | DRS balances automatically |
| Maintenance = downtime | Maintenance = vMotion VMs away first |

---

## Cluster Requirements

### Shared Storage
All hosts in a cluster must see the same storage.

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Host 1  │  │ Host 2  │  │ Host 3  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  │
          ┌───────┴───────┐
          │ Shared Storage │
          │   (SAN/NAS)    │
          │               │
          │  [Datastore1] │
          │  [Datastore2] │
          └───────────────┘
```

**Why?** For vMotion and HA to work, VMs must be accessible from any host.

### Network Connectivity
- Management network between all hosts
- vMotion network (dedicated, high bandwidth)
- VM networks accessible from all hosts

### Compatible Hardware
- Same or similar CPU family (or use EVC)
- Sufficient resources for failover

---

## High Availability (HA)

### What HA Does

When a host fails, HA **restarts** the VMs that were on it onto surviving hosts.

```
BEFORE HOST FAILURE:
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Host 1    │  │   Host 2    │  │   Host 3    │
│  [VM1][VM2] │  │  [VM3][VM4] │  │  [VM5][VM6] │
└─────────────┘  └─────────────┘  └─────────────┘

HOST 2 CRASHES...

AFTER HA RESPONSE:
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Host 1    │  │   Host 2    │  │   Host 3    │
│  [VM1][VM2] │  │    DEAD     │  │  [VM5][VM6] │
│  [VM3]      │  │             │  │  [VM4]      │
└─────────────┘  └─────────────┘  └─────────────┘
```

### Critical Understanding

**HA is NOT live migration. VMs RESTART. There IS downtime.**

- VM was running → Host dies → VM restarts on another host
- Downtime = detection time + restart time
- Typically 1-5 minutes depending on configuration

### How HA Detects Failure

1. **Network Heartbeat**: Hosts ping each other
2. **Datastore Heartbeat**: Hosts write to shared storage
3. If both fail → Host declared dead

### HA Admission Control

Ensures enough capacity exists to handle failures.

**Example:**
- 3 hosts, each with 100 GB RAM
- Admission control: Tolerate 1 host failure
- Reserved capacity: 100 GB (one host worth)
- Available for VMs: 200 GB

If you try to power on a VM that would exceed available capacity, HA blocks it.

**Admission Control Policies:**

| Policy | Description |
|--------|-------------|
| **Host Failures Cluster Tolerates** | Reserve capacity for N host failures |
| **Percentage of Cluster Resources** | Reserve X% of CPU and memory |
| **Dedicated Failover Hosts** | Specific hosts reserved for failover only |

### HA VM Restart Priority

Not all VMs are equal. Configure restart priority:

| Priority | Restart Order |
|----------|---------------|
| **Highest** | First (critical VMs) |
| **High** | Second |
| **Medium** | Third (default) |
| **Low** | Fourth |
| **Lowest** | Last |
| **Disabled** | Don't restart |

**For build infrastructure:**
- Jenkins controller: High
- Build agents: Low or Medium (they're replaceable)

### VM Monitoring

HA can also restart VMs that crash (not just host failures).

**How it works:**
1. VMware Tools sends heartbeats
2. No heartbeat = VM might be dead
3. HA resets the VM

**Settings:**
- **VM Monitoring**: Restart VMs that stop responding
- **Application Monitoring**: Restart VMs if application stops responding (requires app integration)

---

## DRS (Distributed Resource Scheduler)

### What DRS Does

Automatically balances VM workloads across hosts.

```
BEFORE DRS:
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Host 1    │  │   Host 2    │  │   Host 3    │
│   CPU: 90%  │  │   CPU: 20%  │  │   CPU: 30%  │
│  [VM1][VM2] │  │    [VM3]    │  │    [VM4]    │
│  [VM5][VM6] │  │             │  │             │
└─────────────┘  └─────────────┘  └─────────────┘

DRS MIGRATES VMs...

AFTER DRS:
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Host 1    │  │   Host 2    │  │   Host 3    │
│   CPU: 50%  │  │   CPU: 45%  │  │   CPU: 45%  │
│  [VM1][VM2] │  │  [VM3][VM5] │  │  [VM4][VM6] │
└─────────────┘  └─────────────┘  └─────────────┘
```

### DRS Automation Levels

| Level | Behavior |
|-------|----------|
| **Manual** | DRS recommends, you approve each migration |
| **Partially Automated** | Initial placement automatic, migrations need approval |
| **Fully Automated** | Everything automatic |

### DRS Migration Threshold

Controls how aggressive DRS is:

```
Conservative ←────────────────────→ Aggressive
     1          2          3          4          5

1 = Only migrate for critical imbalances
5 = Migrate for any improvement
3 = Default, balanced approach
```

### Affinity Rules

Control which VMs should (or shouldn't) run together.

**VM-VM Affinity:**
- **Keep Together**: VMs always on same host (e.g., app + database)
- **Keep Separate**: VMs never on same host (e.g., redundant servers)

**VM-Host Affinity:**
- **Should Run On**: Prefer certain hosts
- **Must Run On**: Only run on certain hosts
- **Should Not Run On**: Avoid certain hosts
- **Must Not Run On**: Never run on certain hosts

**Example for build agents:**
```
Rule: "Separate Build Agents"
Type: Keep VMs Separate
VMs: jenkins-agent-01, jenkins-agent-02, jenkins-agent-03
Result: Each agent on different host (if possible)
```

Why? If one host dies, you don't lose all build capacity.

### Resource Pools

Divide cluster resources among groups of VMs.

```
Cluster (300 GB RAM, 96 vCPUs)
    │
    ├── Resource Pool: Production (200 GB, 64 vCPUs)
    │       ├── VM: prod-app-01
    │       ├── VM: prod-app-02
    │       └── VM: prod-db-01
    │
    └── Resource Pool: Build (100 GB, 32 vCPUs)
            ├── VM: jenkins-controller
            ├── VM: jenkins-agent-01
            └── VM: jenkins-agent-02
```

**Resource Pool Settings:**

| Setting | Meaning |
|---------|---------|
| **Shares** | Priority relative to other pools (Low/Normal/High/Custom) |
| **Reservation** | Guaranteed resources |
| **Limit** | Maximum resources |
| **Expandable** | Can borrow from parent if available |

---

## EVC (Enhanced vMotion Compatibility)

### The Problem

Different CPU generations have different features. A VM using new CPU features can't vMotion to a host with an older CPU.

### The Solution

EVC masks advanced CPU features so all hosts in a cluster look the same.

```
Without EVC:
Host 1 (Intel Skylake) ←→ Host 2 (Intel Haswell)
vMotion FAILS (CPU incompatible)

With EVC (set to Haswell):
Host 1 (presents as Haswell) ←→ Host 2 (Haswell)
vMotion WORKS
```

### EVC Modes

Set to the **oldest CPU generation** in your cluster.

**Intel:**
- Merom, Penryn, Nehalem, Westmere, Sandy Bridge, Ivy Bridge, Haswell, Broadwell, Skylake, Cascade Lake, Ice Lake...

**AMD:**
- Barcelona, Shanghai, Istanbul, Bulldozer, Piledriver, Steamroller, Zen, Zen 2, Zen 3...

### EVC Rules

1. Set EVC before adding hosts with newer CPUs
2. Can raise EVC level (expose more features) if all hosts support it
3. Can't lower EVC level while VMs are running
4. VMs must be powered off to change EVC

---

## Maintenance Mode

When you need to work on a host:

1. **Right-click host → Maintenance Mode → Enter Maintenance Mode**
2. DRS migrates all VMs off the host
3. Host shows "Maintenance Mode"
4. Do your work (patches, hardware, etc.)
5. **Exit Maintenance Mode**
6. DRS may migrate VMs back

**What happens to VMs:**
- With DRS: Automatically migrated
- Without DRS: You must manually migrate or power off

---

## Cluster Best Practices

### Design

1. **Minimum 3 hosts** for HA (better fault tolerance)
2. **Homogeneous hardware** when possible (same CPU, RAM)
3. **Enable EVC** from the start
4. **Size for N+1** (can lose one host and still run)

### HA Configuration

1. **Enable admission control** (don't overcommit)
2. **Configure VM restart priority** (critical VMs first)
3. **Set appropriate heartbeat datastores**
4. **Test failover** before you need it

### DRS Configuration

1. **Start with Partially Automated** until you trust it
2. **Use affinity rules** for critical workloads
3. **Monitor DRS recommendations** even in auto mode
4. **Don't over-constrain** with too many rules

### Monitoring

1. **Set up alerts** for host failures
2. **Monitor cluster capacity** (don't run at 100%)
3. **Review DRS migrations** for patterns
4. **Test HA periodically**

---

## Cluster Troubleshooting

### HA Issues

**Problem:** HA not restarting VMs
**Check:**
- Is HA enabled?
- Is admission control blocking?
- Are there enough resources?
- Check HA agent status on hosts

**Problem:** False failovers
**Check:**
- Network stability
- Datastore heartbeat configuration
- Host isolation response settings

### DRS Issues

**Problem:** DRS not migrating VMs
**Check:**
- Is DRS enabled?
- Automation level (Manual needs approval)
- Affinity rules blocking migration
- vMotion network configured?

**Problem:** Too many migrations
**Check:**
- Migration threshold (lower it)
- Resource contention
- Affinity rules

### vMotion Failures

**Problem:** vMotion fails
**Common causes:**
- CPU incompatibility (need EVC)
- No shared storage
- vMotion network misconfigured
- Firewall blocking
- VM has device preventing migration (USB, CD mounted)

---

## What's Next?

Next file: Storage and Networking—the infrastructure that makes it all work.
