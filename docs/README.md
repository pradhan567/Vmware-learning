# VMware Infrastructure Documentation

## For Build Infrastructure Engineers

This documentation covers VMware administration from the ground up, specifically tailored for supporting Jenkins build infrastructure.

---

## Document Index

| # | File | Topic | What You'll Learn |
|---|------|-------|-------------------|
| 01 | [01-what-is-virtualization.md](./01-what-is-virtualization.md) | Virtualization Fundamentals | What virtualization is, why it exists, hypervisor types |
| 02 | [02-vmware-basics.md](./02-vmware-basics.md) | VMware Products | ESXi, vCenter, vSphere, licensing |
| 03 | [03-esxi-hypervisor.md](./03-esxi-hypervisor.md) | ESXi Deep Dive | Architecture, commands, networking, storage basics |
| 04 | [04-vcenter-server.md](./04-vcenter-server.md) | vCenter Management | Hierarchy, features, permissions, backup |
| 05 | [05-vms-and-templates.md](./05-vms-and-templates.md) | VMs and Templates | VM components, files, snapshots, templates |
| 06 | [06-clusters-and-ha.md](./06-clusters-and-ha.md) | Clusters & HA | High availability, DRS, resource pools, EVC |
| 07 | [07-storage-and-networking.md](./07-storage-and-networking.md) | Storage & Networking | SAN/NAS, vSwitches, VLANs, port groups |
| 08 | [08-vmware-for-build-infra.md](./08-vmware-for-build-infra.md) | Build Infrastructure | Jenkins integration, agent provisioning, capacity |
| 09 | [09-automation-with-vmware.md](./09-automation-with-vmware.md) | Automation | Terraform, Ansible, Packer examples |
| 10 | [10-troubleshooting-guide.md](./10-troubleshooting-guide.md) | Troubleshooting | Common problems, diagnostics, fixes |

---

## Reading Order

**If you're completely new:**
Start at 01 and read sequentially. Each document builds on the previous.

**If you have some Linux/infra experience:**
- Skim 01-02 for VMware-specific terminology
- Focus on 03-07 for core concepts
- Study 08-10 for practical application

**If you need to do something specific:**
- Provision VMs → 05, 09
- Fix something broken → 10
- Set up automation → 09
- Understand architecture → 03, 04, 06, 07

---

## Quick Reference

### Key URLs
```
vCenter Web UI:     https://<vcenter-fqdn>/ui
VCSA Management:    https://<vcenter-fqdn>:5480
ESXi Host Client:   https://<esxi-ip>/ui
```

### Essential Commands
```bash
# ESXi - List VMs
vim-cmd vmsvc/getallvms

# ESXi - VM power operations
vim-cmd vmsvc/power.on <vmid>
vim-cmd vmsvc/power.off <vmid>

# vCenter - Check services
service-control --status --all

# govc - List inventory
govc ls /datacenter/vm/
```

### Key Ports
| Port | Service |
|------|---------|
| 443 | vCenter/ESXi HTTPS |
| 902 | VMware Auth |
| 8000 | vMotion |

---

## Related Tools

| Tool | Purpose | Documentation |
|------|---------|---------------|
| **Terraform** | Infrastructure provisioning | [terraform.io](https://terraform.io) |
| **Ansible** | Configuration management | [ansible.com](https://ansible.com) |
| **Packer** | Image building | [packer.io](https://packer.io) |
| **govc** | vSphere CLI | [github.com/vmware/govmomi](https://github.com/vmware/govmomi) |
| **PowerCLI** | PowerShell for VMware | [VMware Docs](https://developer.vmware.com/powercli) |

---

## Contributing

Found an error? Have a better explanation? Update these docs and share with the team.

---

*Last updated: 2026*
