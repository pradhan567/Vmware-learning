# VMware Troubleshooting Guide

## Troubleshooting Mindset

Before diving into specific problems:

1. **Don't panic.** Most issues have simple causes.
2. **Gather information first.** Logs, metrics, recent changes.
3. **Check the obvious.** Is it powered on? Is the network cable plugged in?
4. **Change one thing at a time.** Otherwise you won't know what fixed it.
5. **Document what you did.** Future you will thank present you.

---

## Quick Diagnostic Commands

### On ESXi Host (SSH)

```bash
# Check ESXi version
vmware -v

# Check host uptime
uptime

# List all VMs
vim-cmd vmsvc/getallvms

# Get VM power state
vim-cmd vmsvc/power.getstate <vmid>

# Check host services
/etc/init.d/hostd status
/etc/init.d/vpxa status

# Check storage
esxcli storage filesystem list
esxcli storage core path list

# Check network
esxcli network nic list
esxcli network vswitch standard list
esxcli network ip interface list

# Real-time performance
esxtop
```

### On vCenter (VCSA SSH)

```bash
# Check all services
service-control --status --all

# Check specific service
service-control --status vpxd

# Start all services
service-control --start --all

# Check disk space
df -h

# Check database
/opt/vmware/vpostgres/current/bin/psql -U postgres -d VCDB -c "SELECT 1;"

# Tail vCenter logs
tail -f /var/log/vmware/vpxd/vpxd.log

# Check certificate status
/usr/lib/vmware-vmca/bin/certificate-manager
```

### From Management Workstation

```bash
# govc commands
export GOVC_URL=vcenter.example.com
export GOVC_USERNAME=administrator@vsphere.local
export GOVC_PASSWORD=secret
export GOVC_INSECURE=true

govc about                    # vCenter info
govc ls                       # List inventory
govc host.info                # Host details
govc vm.info <vm-name>        # VM details
govc datastore.info           # Datastore info
govc events                   # Recent events
```

---

## VM Problems

### VM Won't Power On

**Symptoms:** Click "Power On" → Error message or nothing happens

**Diagnostic steps:**

1. **Check the error message.** Read it carefully.

2. **Check resources:**
   ```
   vCenter → Host → Summary → Resource Usage
   ```
   - Is there enough CPU/RAM?
   - Is admission control blocking?

3. **Check datastore:**
   ```
   vCenter → Datastore → Summary
   ```
   - Is there free space?
   - Is the datastore accessible?

4. **Check for locks:**
   ```bash
   # SSH to ESXi
   vmkfstools -D /vmfs/volumes/datastore/vm/vm-flat.vmdk
   ```
   Look for "lock" information.

5. **Check VM files:**
   ```bash
   ls -la /vmfs/volumes/datastore/vm/
   ```
   - Are all files present?
   - Are there stale .lck files?

**Common fixes:**

| Problem | Solution |
|---------|----------|
| Not enough resources | Free up resources or migrate other VMs |
| Disk locked | Kill process holding lock, or restart host |
| Stale lock files | Remove .lck directories |
| Snapshot issues | Consolidate snapshots |
| Invalid configuration | Edit .vmx file or recreate VM |

### VM Stuck in "Powered On" but Not Responding

**Symptoms:** VM shows as powered on, but guest OS unresponsive

**Diagnostic steps:**

1. **Check VMware Tools status:**
   ```
   vCenter → VM → Summary → VMware Tools
   ```
   - Running = Guest OS is alive
   - Not running = Guest might be hung

2. **Check VM console:**
   ```
   vCenter → VM → Launch Web Console
   ```
   - Blue screen? Kernel panic? Login prompt?

3. **Check VM performance:**
   ```
   vCenter → VM → Monitor → Performance
   ```
   - CPU at 100%? Memory swapping?

4. **Check host performance:**
   - Is the host overloaded?

**Fixes:**

| Situation | Action |
|-----------|--------|
| Guest OS hung | Reset VM (hard reboot) |
| Guest OS crashed | Power off, power on |
| Resource starvation | Increase resources or reduce load |
| VMware Tools issue | Reinstall VMware Tools |

### VM Performance is Slow

**Symptoms:** Applications inside VM are sluggish

**Diagnostic steps:**

1. **Check inside the VM:**
   ```bash
   top           # CPU usage
   free -m       # Memory usage
   iostat -x 1   # Disk I/O
   sar -n DEV 1  # Network I/O
   ```

2. **Check VM metrics in vCenter:**
   ```
   VM → Monitor → Performance → Advanced
   ```
   Key metrics:
   - **CPU Ready %**: Time waiting for physical CPU (>5% is bad)
   - **Memory Ballooned**: Memory reclaimed by host
   - **Disk Latency**: >20ms is concerning

3. **Check host metrics:**
   ```bash
   # SSH to ESXi
   esxtop
   # Press 'c' for CPU, 'm' for memory, 'd' for disk, 'n' for network
   ```

4. **Check storage:**
   ```
   vCenter → Datastore → Monitor → Performance
   ```
   - High latency = storage problem

**Common causes and fixes:**

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| High CPU Ready | Host overcommitted | Reduce VMs or add hosts |
| Memory ballooning | Host memory pressure | Add RAM or reduce VMs |
| High disk latency | Storage overloaded | Spread VMs across datastores |
| Network drops | NIC saturation | Add NICs or reduce traffic |

---

## Host Problems

### Host Disconnected from vCenter

**Symptoms:** vCenter shows host as "Not Responding" or "Disconnected"

**Diagnostic steps:**

1. **Can you ping the host?**
   ```bash
   ping <host-ip>
   ```

2. **Can you access ESXi directly?**
   ```
   https://<host-ip>/ui
   ```

3. **SSH to host and check vpxa:**
   ```bash
   /etc/init.d/vpxa status
   /etc/init.d/vpxa restart
   ```

4. **Check vCenter logs:**
   ```bash
   # On VCSA
   tail -f /var/log/vmware/vpxd/vpxd.log | grep <host-ip>
   ```

**Common causes and fixes:**

| Cause | Fix |
|-------|-----|
| Network issue | Check cables, switches, VLANs |
| vpxa crashed | Restart vpxa service |
| Host overloaded | Wait or restart management agents |
| Certificate issue | Reconnect host in vCenter |
| Firewall blocking | Check firewall rules |

### Host Purple Screen of Death (PSOD)

**Symptoms:** Host crashes, console shows purple screen with error

**Immediate actions:**

1. **Take a photo of the screen.** The error message is critical.
2. **Note the time.** For log correlation.
3. **Reboot the host.** VMs will restart via HA.

**Post-mortem:**

1. **Collect logs:**
   ```bash
   # After host is back up
   vm-support
   ```
   This creates a support bundle.

2. **Check /var/log/vmkernel.log** for errors before crash.

3. **Common causes:**
   - Hardware failure (RAM, CPU, NIC)
   - Driver bug
   - Firmware issue
   - Kernel bug

4. **Contact VMware support** with the support bundle.

### Host in Maintenance Mode Won't Exit

**Symptoms:** Host stuck in maintenance mode

**Diagnostic steps:**

1. **Check for running tasks:**
   ```
   vCenter → Host → Monitor → Tasks
   ```

2. **Check for HA issues:**
   - Is HA trying to restart VMs?
   - Are there resource constraints?

3. **Force exit (if safe):**
   ```bash
   # SSH to host
   vim-cmd hostsvc/maintenance_mode_exit
   ```

---

## Storage Problems

### Datastore Not Accessible

**Symptoms:** Datastore shows as inaccessible, VMs can't start

**Diagnostic steps:**

1. **Check storage connectivity:**
   ```bash
   # SSH to ESXi
   esxcli storage core path list
   ```
   Look for "dead" paths.

2. **Rescan storage:**
   ```
   vCenter → Host → Configure → Storage Adapters → Rescan
   ```

3. **Check storage array:**
   - Is the array online?
   - Are LUNs presented?

4. **For NFS:**
   ```bash
   # SSH to ESXi
   esxcli storage nfs list
   vmkping <nfs-server-ip>
   ```

**Common causes and fixes:**

| Cause | Fix |
|-------|-----|
| Network issue | Check cables, switches |
| Storage array problem | Check array management |
| LUN masking changed | Re-present LUNs |
| NFS server down | Restart NFS server |
| iSCSI session dropped | Rescan adapter |

### Datastore Running Out of Space

**Symptoms:** Alerts about low space, VMs can't write

**Immediate actions:**

1. **Identify large consumers:**
   ```
   vCenter → Datastore → VMs
   ```
   Sort by provisioned space.

2. **Check for snapshots:**
   ```
   vCenter → VM → Snapshots → Manage Snapshots
   ```
   Snapshots grow over time!

3. **Check for orphaned files:**
   ```bash
   # SSH to ESXi
   ls -la /vmfs/volumes/datastore/
   ```
   Look for folders without corresponding VMs.

**Fixes:**

| Action | How |
|--------|-----|
| Delete snapshots | Consolidate or delete old snapshots |
| Delete orphaned files | Remove folders for deleted VMs |
| Storage vMotion | Move VMs to other datastores |
| Expand datastore | Add capacity at storage level |
| Thin to thick | Convert thin disks (uses actual space) |

### High Storage Latency

**Symptoms:** VMs slow, high disk wait times

**Diagnostic steps:**

1. **Check datastore latency:**
   ```
   vCenter → Datastore → Monitor → Performance
   ```
   - Read latency
   - Write latency
   - >20ms is concerning

2. **Check per-VM latency:**
   ```
   vCenter → VM → Monitor → Performance → Disk
   ```

3. **Check storage array:**
   - Queue depth
   - Cache hit ratio
   - Disk utilization

4. **Check multipathing:**
   ```bash
   esxcli storage core path list
   ```
   Are all paths active?

**Fixes:**

| Cause | Fix |
|-------|-----|
| Storage overloaded | Spread VMs across datastores |
| Path failure | Fix multipathing |
| Disk contention | Use Storage DRS |
| Slow storage tier | Move to faster storage |

---

## Network Problems

### VMs Can't Reach Network

**Symptoms:** VM has no network connectivity

**Diagnostic steps:**

1. **Check inside VM:**
   ```bash
   ip addr          # Is there an IP?
   ip route         # Is there a gateway?
   ping <gateway>   # Can reach gateway?
   ```

2. **Check VM network adapter:**
   ```
   vCenter → VM → Edit Settings → Network Adapter
   ```
   - Connected?
   - Correct port group?

3. **Check port group:**
   ```
   vCenter → Networking → Port Group
   ```
   - Correct VLAN?
   - Uplinks active?

4. **Check physical switch:**
   - Is the port up?
   - Is the VLAN configured?

**Common causes and fixes:**

| Cause | Fix |
|-------|-----|
| VM NIC disconnected | Connect in VM settings |
| Wrong port group | Change to correct port group |
| VLAN mismatch | Fix VLAN on port group or switch |
| Uplink down | Check physical cables |
| IP conflict | Change IP address |

### vMotion Fails

**Symptoms:** Can't migrate VM between hosts

**Error messages and fixes:**

| Error | Cause | Fix |
|-------|-------|-----|
| "CPU incompatible" | Different CPU generations | Enable EVC |
| "No compatible host" | Resource constraints | Free up resources |
| "Network not accessible" | vMotion network issue | Check VMkernel config |
| "Datastore not accessible" | Storage not shared | Use Storage vMotion |
| "Device prevents migration" | CD/USB attached | Disconnect devices |

**Diagnostic steps:**

1. **Check vMotion VMkernel:**
   ```
   vCenter → Host → Configure → VMkernel adapters
   ```
   - vMotion enabled?
   - Same network on both hosts?

2. **Check compatibility:**
   ```
   vCenter → VM → Migrate → Check compatibility
   ```

3. **Check firewall:**
   - Port 8000 (vMotion) open between hosts?

---

## vCenter Problems

### vCenter Services Won't Start

**Symptoms:** Can't access vCenter, services down

**Diagnostic steps:**

1. **SSH to VCSA:**
   ```bash
   ssh root@vcenter
   ```

2. **Check service status:**
   ```bash
   service-control --status --all
   ```

3. **Check disk space:**
   ```bash
   df -h
   ```
   If /storage is full, vCenter won't work.

4. **Check logs:**
   ```bash
   tail -100 /var/log/vmware/vpxd/vpxd.log
   ```

**Common fixes:**

| Problem | Fix |
|---------|-----|
| Disk full | Clean up logs, expand disk |
| Service crashed | Restart specific service |
| Database issue | Check PostgreSQL logs |
| Certificate expired | Renew certificates |

### Can't Log In to vCenter

**Symptoms:** Login fails, authentication errors

**Diagnostic steps:**

1. **Check SSO service:**
   ```bash
   service-control --status vmware-stsd
   ```

2. **Check time sync:**
   ```bash
   date
   ntpq -p
   ```
   Time must be synchronized!

3. **Check AD/LDAP connectivity:**
   ```bash
   # If using AD authentication
   ping <domain-controller>
   ```

4. **Try local account:**
   ```
   administrator@vsphere.local
   ```
   This bypasses AD.

**Fixes:**

| Cause | Fix |
|-------|-----|
| SSO service down | Restart vmware-stsd |
| Time out of sync | Fix NTP |
| AD unreachable | Check network, use local account |
| Password expired | Reset in vCenter |
| Certificate issue | Renew certificates |

---

## Cluster Problems

### HA Not Working

**Symptoms:** Host fails but VMs don't restart

**Diagnostic steps:**

1. **Is HA enabled?**
   ```
   vCenter → Cluster → Configure → vSphere Availability
   ```

2. **Check HA status:**
   ```
   vCenter → Cluster → Monitor → vSphere HA
   ```
   - All hosts should show "Connected"

3. **Check HA agent:**
   ```bash
   # SSH to ESXi
   /etc/init.d/fdm status
   ```

4. **Check heartbeat datastores:**
   ```
   vCenter → Cluster → Configure → vSphere Availability → Heartbeat Datastores
   ```

**Common issues:**

| Problem | Fix |
|---------|-----|
| HA agent not running | Reconfigure HA on host |
| No heartbeat datastores | Configure shared storage |
| Admission control blocking | Adjust admission control policy |
| Network isolation | Check management network |

### DRS Not Migrating VMs

**Symptoms:** Cluster imbalanced, DRS not moving VMs

**Diagnostic steps:**

1. **Is DRS enabled?**
   ```
   vCenter → Cluster → Configure → vSphere DRS
   ```

2. **Check automation level:**
   - Manual = requires approval
   - Partially automated = initial placement only
   - Fully automated = automatic migrations

3. **Check DRS recommendations:**
   ```
   vCenter → Cluster → Monitor → vSphere DRS → Recommendations
   ```

4. **Check affinity rules:**
   ```
   vCenter → Cluster → Configure → VM/Host Rules
   ```
   Rules might be preventing migration.

5. **Check vMotion:**
   - Can VMs migrate manually?

**Fixes:**

| Cause | Fix |
|-------|-----|
| Manual mode | Change to automated or approve recommendations |
| Affinity rules | Adjust or remove conflicting rules |
| vMotion broken | Fix vMotion network |
| Threshold too conservative | Increase migration threshold |

---

## Snapshot Problems

### Snapshot Won't Delete

**Symptoms:** "Delete snapshot" runs forever or fails

**Diagnostic steps:**

1. **Check snapshot size:**
   ```
   vCenter → VM → Snapshots → Manage Snapshots
   ```
   Large snapshots take time to consolidate.

2. **Check datastore space:**
   Consolidation needs temporary space.

3. **Check for locks:**
   ```bash
   # SSH to ESXi
   vmkfstools -D /vmfs/volumes/datastore/vm/vm-000001.vmdk
   ```

**Fixes:**

| Situation | Action |
|-----------|--------|
| Large snapshot | Wait (can take hours) |
| No space | Free up space first |
| Locked files | Identify and kill locking process |
| Corrupted snapshot | VMware support |

### Snapshot Consolidation Needed

**Symptoms:** Warning "Virtual machine disks consolidation needed"

**Cause:** Snapshot was deleted but delta files remain.

**Fix:**
```
vCenter → VM → Snapshots → Consolidate
```

If consolidation fails:
1. Check datastore space
2. Check for locks
3. Try during low I/O period
4. Contact VMware support if persistent

---

## Log Locations

### ESXi Logs

| Log | Location | Purpose |
|-----|----------|---------|
| vmkernel | /var/log/vmkernel.log | Kernel messages |
| hostd | /var/log/hostd.log | Host management |
| vpxa | /var/log/vpxa.log | vCenter agent |
| vmkwarning | /var/log/vmkwarning.log | Warnings |
| vobd | /var/log/vobd.log | Observations |

### vCenter Logs

| Log | Location | Purpose |
|-----|----------|---------|
| vpxd | /var/log/vmware/vpxd/vpxd.log | Main vCenter log |
| vSphere Client | /var/log/vmware/vsphere-ui/ | Web client |
| SSO | /var/log/vmware/sso/ | Authentication |
| PostgreSQL | /var/log/vmware/vpostgres/ | Database |

### Collecting Support Bundles

**ESXi:**
```bash
vm-support
# Creates bundle in /var/tmp/
```

**vCenter:**
```
vCenter → Menu → Administration → Support → Export Support Bundle
```

---

## Escalation Checklist

Before escalating to VMware support:

1. ☐ Collected support bundle
2. ☐ Documented timeline of events
3. ☐ Noted any recent changes
4. ☐ Captured error messages/screenshots
5. ☐ Checked VMware KB for known issues
6. ☐ Verified support contract is active

**VMware Support Portal:** https://customerconnect.vmware.com/

---

## Quick Reference Card

### Emergency Commands

```bash
# Force power off VM
vim-cmd vmsvc/power.off <vmid>

# Force restart management agents
/etc/init.d/hostd restart
/etc/init.d/vpxa restart

# Emergency vMotion (if UI broken)
vim-cmd vmotion/migrate <vmid> <dest-host>

# Kill stuck task
# (Get task ID from mob: https://<host>/mob)
vim-cmd vimsvc/task_cancel <task-id>
```

### Key Ports

| Port | Service |
|------|---------|
| 443 | vCenter/ESXi web |
| 902 | VMware Auth |
| 8000 | vMotion |
| 8100 | Fault Tolerance |
| 2049 | NFS |
| 3260 | iSCSI |

### Useful URLs

| URL | Purpose |
|-----|---------|
| https://vcenter/ui | vSphere Client |
| https://vcenter:5480 | VCSA Management |
| https://esxi/ui | ESXi Host Client |
| https://esxi/mob | Managed Object Browser |

---

## Final Advice

1. **Keep calm.** Panic leads to mistakes.
2. **Read error messages.** They usually tell you what's wrong.
3. **Check recent changes.** Most problems follow changes.
4. **Use the logs.** They're your best friend.
5. **Don't be afraid to ask.** VMware community and support exist for a reason.
6. **Document everything.** Build your own runbook over time.

Good luck. You've got this.
