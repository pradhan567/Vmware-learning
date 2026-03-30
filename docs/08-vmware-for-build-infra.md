# VMware for Build Infrastructure

## The Big Picture

You're not managing VMware for fun. You're managing it to **support software builds**.

```
┌─────────────────────────────────────────────────────────────┐
│                    Developer Workflow                        │
│                                                              │
│  Developer pushes code                                       │
│         │                                                    │
│         ▼                                                    │
│  Jenkins detects change                                      │
│         │                                                    │
│         ▼                                                    │
│  Jenkins assigns build to agent (VM on VMware)              │
│         │                                                    │
│         ▼                                                    │
│  Build runs inside VM                                        │
│         │                                                    │
│         ▼                                                    │
│  Artifacts produced (RPMs, binaries, etc.)                  │
│         │                                                    │
│         ▼                                                    │
│  VM cleaned up or reused                                     │
└─────────────────────────────────────────────────────────────┘
```

Your job: Make sure that middle part (the VM infrastructure) **never fails**.

---

## Why VMs for Build Agents?

### Isolation
Each build runs in its own environment. Build A can't corrupt Build B.

### Consistency
Every agent starts from the same template. No "works on my machine" problems.

### Scalability
Need more capacity? Clone more VMs. Need less? Delete them.

### Clean State
Build left garbage? Destroy VM, create fresh one. Or revert to snapshot.

### Security
Builds can't escape their VM. Malicious code is contained.

---

## Architecture: Jenkins + VMware

```
┌─────────────────────────────────────────────────────────────┐
│                     Jenkins Controller                       │
│                    (VM on VMware)                            │
│                                                              │
│  - Manages jobs and pipelines                                │
│  - Assigns work to agents                                    │
│  - Stores build history                                      │
│  - Web UI for users                                          │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Jenkins Agent  │ │  Jenkins Agent  │ │  Jenkins Agent  │
│   (VM #1)       │ │   (VM #2)       │ │   (VM #3)       │
│                 │ │                 │ │                 │
│ - Runs builds   │ │ - Runs builds   │ │ - Runs builds   │
│ - Has tools     │ │ - Has tools     │ │ - Has tools     │
│ - Temporary     │ │ - Temporary     │ │ - Temporary     │
└─────────────────┘ └─────────────────┘ └─────────────────┘
        │                   │                   │
        └───────────────────┴───────────────────┘
                            │
                    VMware vSphere
                    (ESXi + vCenter)
```

---

## VM Sizing for Build Agents

### Typical Build Agent Specs

| Workload Type | vCPU | RAM | Disk |
|---------------|------|-----|------|
| Light (scripts, small projects) | 2 | 4 GB | 50 GB |
| Medium (Java/Maven, Node.js) | 4 | 8 GB | 100 GB |
| Heavy (C++ compilation, large projects) | 8 | 16 GB | 200 GB |
| Extreme (Android builds, monorepos) | 16 | 32 GB | 500 GB |

### Disk Considerations

**Thin provisioning:** Good for agents. They're temporary anyway.

**SSD storage:** Builds are I/O intensive. Spinning disks will be slow.

**Local scratch space:** Some builds need fast temporary storage.

---

## Template Strategy

### Base Template Hierarchy

```
ubuntu-22.04-base
    │
    ├── ubuntu-22.04-jenkins-agent
    │       │
    │       ├── ubuntu-22.04-java-agent (Java 11, 17, 21)
    │       │
    │       ├── ubuntu-22.04-node-agent (Node.js 18, 20)
    │       │
    │       └── ubuntu-22.04-cpp-agent (GCC, Clang, CMake)
    │
    └── ubuntu-22.04-test-runner
            │
            └── ubuntu-22.04-selenium (browsers, drivers)
```

### What Goes in a Jenkins Agent Template

```
1. Base OS (minimal install)
2. open-vm-tools
3. Java (for Jenkins agent)
4. Jenkins agent JAR or configured for JNLP
5. Build tools:
   - Git
   - Maven/Gradle (Java)
   - npm/yarn (Node.js)
   - gcc/make (C/C++)
   - Python
6. SSH keys for Git access
7. Certificates for internal services
8. Monitoring agent (optional)
9. Cleanup scripts
```

### Template Maintenance

**Monthly:**
- Update OS packages
- Update build tools
- Security patches
- Test builds still work

**Process:**
1. Clone template to VM
2. Power on
3. Update everything
4. Test
5. Shut down
6. Convert back to template
7. Update version (ubuntu-22.04-java-agent-v2)

---

## Provisioning Strategies

### Static Agents
VMs always running, waiting for work.

**Pros:**
- Instant availability
- No provisioning delay

**Cons:**
- Wasted resources when idle
- Agents can get "dirty" over time

### Dynamic Agents
VMs created on-demand, destroyed after use.

**Pros:**
- Clean environment every time
- No wasted resources
- Better isolation

**Cons:**
- Provisioning takes time (1-5 minutes)
- More complex setup

### Hybrid Approach
Keep some static agents for immediate work, spin up dynamic agents for overflow.

```
┌─────────────────────────────────────────────────────────────┐
│                      Jenkins                                 │
│                                                              │
│  Static Pool (always on):                                    │
│  [Agent-1] [Agent-2] [Agent-3]                              │
│                                                              │
│  Dynamic Pool (on-demand):                                   │
│  [       ] [       ] [       ] ← Created when needed        │
│                                                              │
│  When queue > static capacity → provision dynamic agents    │
│  When build done → destroy dynamic agent                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Jenkins VMware Integration

### vSphere Cloud Plugin

Jenkins plugin that provisions VMs from vSphere.

**Configuration:**
1. Install "vSphere Cloud Plugin" in Jenkins
2. Configure vCenter connection
3. Define VM templates
4. Set provisioning rules

**How it works:**
1. Build enters queue
2. No available agent
3. Plugin clones VM from template
4. VM boots, connects to Jenkins
5. Build runs
6. Build finishes
7. VM destroyed (or kept for reuse)

### Snapshot-based Agents

Alternative approach using snapshots:

1. Create agent VM
2. Configure everything
3. Take snapshot "clean-state"
4. After each build, revert to snapshot

**Pros:**
- Faster than full clone
- Guaranteed clean state

**Cons:**
- Snapshot performance overhead
- Snapshot management complexity

---

## Resource Management

### Resource Pools for Build Infrastructure

```
vSphere Cluster
    │
    ├── Resource Pool: Production (protected)
    │       └── Production VMs
    │
    └── Resource Pool: Build Infrastructure
            │
            ├── Resource Pool: Jenkins Controllers
            │       └── jenkins-controller-01
            │
            ├── Resource Pool: Static Agents
            │       ├── agent-static-01
            │       ├── agent-static-02
            │       └── agent-static-03
            │
            └── Resource Pool: Dynamic Agents
                    ├── agent-dynamic-xxxx
                    └── (created/destroyed as needed)
```

### Resource Pool Settings

| Pool | Shares | Reservation | Limit |
|------|--------|-------------|-------|
| Jenkins Controllers | High | 8 GB RAM, 4 GHz CPU | None |
| Static Agents | Normal | None | None |
| Dynamic Agents | Low | None | 80% of remaining |

**Why?** If resources get tight, dynamic agents get throttled first. Controllers and static agents keep running.

### DRS Rules for Build Agents

**Anti-affinity rule:** Keep agents on different hosts.

```
Rule: "Separate Build Agents"
Type: Separate Virtual Machines
VMs: agent-static-01, agent-static-02, agent-static-03
```

**Why?** If one host dies, you don't lose all build capacity.

---

## Storage for Builds

### Datastore Strategy

```
Datastore: build-agents-fast (SSD)
├── jenkins-controller
├── agent-static-01
├── agent-static-02
└── agent-static-03

Datastore: build-agents-dynamic (SSD, thin provisioned)
├── agent-dynamic-xxxx
└── (temporary VMs)

Datastore: build-artifacts (NAS, large capacity)
└── Mounted inside VMs for artifact storage
```

### Artifact Storage

Builds produce artifacts (RPMs, JARs, binaries). Don't store them on agent VMs.

**Options:**
1. **NFS mount:** Shared storage mounted in all agents
2. **Artifact server:** Nexus, Artifactory, S3
3. **Jenkins artifact storage:** Built-in, but doesn't scale

---

## Networking for Build Agents

### Network Segmentation

```
VLAN 100: Management
├── vCenter
├── ESXi management
└── Jenkins controller (management interface)

VLAN 200: Build Network
├── Jenkins controller (agent communication)
├── All build agents
├── Git servers
└── Artifact servers

VLAN 300: External Access
└── Jenkins controller (web UI, webhooks)
```

### Firewall Rules

| Source | Destination | Port | Purpose |
|--------|-------------|------|---------|
| Agents | Jenkins Controller | 50000 | JNLP agent connection |
| Agents | Git Server | 22, 443 | Code checkout |
| Agents | Artifact Server | 443 | Upload/download artifacts |
| Jenkins | vCenter | 443 | VM provisioning |
| Developers | Jenkins | 443 | Web UI |
| GitHub/GitLab | Jenkins | 443 | Webhooks |

---

## Monitoring Build Infrastructure

### What to Monitor

**VMware level:**
- Host CPU/memory usage
- Datastore capacity and latency
- VM performance metrics
- HA/DRS events

**Jenkins level:**
- Build queue length
- Agent availability
- Build success/failure rate
- Build duration trends

### Alerts to Configure

| Condition | Severity | Action |
|-----------|----------|--------|
| Host CPU > 90% for 10 min | Warning | Check for runaway builds |
| Datastore < 10% free | Critical | Clean up or expand |
| Agent offline | Warning | Check VM status |
| Build queue > 20 for 30 min | Warning | Provision more agents |
| Jenkins controller unresponsive | Critical | Page on-call |

---

## Disaster Recovery

### What Can Go Wrong

| Failure | Impact | Recovery |
|---------|--------|----------|
| Single agent dies | One build fails | Automatic retry on another agent |
| ESXi host dies | Multiple agents lost | HA restarts VMs, builds retry |
| vCenter dies | Can't provision new agents | Static agents keep working |
| Jenkins controller dies | All builds stop | Restore from backup |
| Storage failure | Everything stops | Restore from backup, rebuild |

### Backup Strategy

**Jenkins Controller:**
- Daily backup of JENKINS_HOME
- Configuration as code (store in Git)
- Test restore monthly

**Templates:**
- Export as OVA
- Store in separate location
- Version control template definitions

**vCenter:**
- Built-in backup to remote location
- Test restore quarterly

---

## Capacity Planning

### Metrics to Track

1. **Peak concurrent builds:** How many builds run simultaneously?
2. **Average build duration:** How long do builds take?
3. **Build queue wait time:** How long do builds wait for agents?
4. **Agent utilization:** What percentage of time are agents busy?

### Capacity Formula

```
Required Agents = (Peak Builds × Average Duration) / Target Wait Time

Example:
- Peak: 50 concurrent builds
- Average duration: 30 minutes
- Target wait: 5 minutes

Required = (50 × 30) / (30 + 5) = 43 agents
```

### Scaling Triggers

| Metric | Threshold | Action |
|--------|-----------|--------|
| Queue wait > 10 min | Sustained | Add more agents |
| Agent utilization < 30% | Sustained | Remove agents |
| Build failures due to resources | Any | Increase agent specs |

---

## Common Problems and Solutions

### Problem: Builds Slow

**Possible causes:**
1. Agent undersized (CPU/RAM)
2. Storage latency
3. Network bottleneck
4. Overcommitted host

**Diagnosis:**
```bash
# On agent VM
top                    # CPU/memory usage
iostat -x 1           # Disk I/O
sar -n DEV 1          # Network I/O

# On ESXi
esxtop                # Overall host stats
```

### Problem: Agent Won't Connect

**Check:**
1. VM powered on?
2. Network connectivity (ping Jenkins)
3. Jenkins agent service running?
4. Firewall blocking port 50000?
5. Agent configured correctly?

### Problem: Provisioning Fails

**Check:**
1. vCenter connectivity from Jenkins
2. Template exists and accessible?
3. Datastore has space?
4. Resource pool has capacity?
5. Network/port group exists?

### Problem: Builds Fail Randomly

**Possible causes:**
1. Flaky tests (not infra)
2. Resource contention
3. Network timeouts
4. Storage issues

**Diagnosis:**
- Check if failures correlate with specific hosts
- Check if failures correlate with time of day
- Review VM performance during failure

---

## What's Next?

Next file: Automation with VMware—using Terraform, Ansible, and Packer to manage infrastructure as code.
