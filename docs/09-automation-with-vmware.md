# Automation with VMware: Terraform, Ansible, and Packer

## Why Automate?

Clicking through vCenter UI doesn't scale. When you need to:
- Create 50 identical VMs
- Update 100 agent configurations
- Rebuild templates monthly
- Reproduce environments exactly

You need automation. **Infrastructure as Code (IaC)**.

---

## The Automation Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    Automation Tools                          │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Packer    │  │  Terraform  │  │   Ansible   │         │
│  │             │  │             │  │             │         │
│  │ Build       │  │ Provision   │  │ Configure   │         │
│  │ Templates   │  │ VMs         │  │ VMs         │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         │                │                │                  │
│         ▼                ▼                ▼                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  VMware vSphere API                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                            │                                 │
│                            ▼                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              vCenter / ESXi Hosts                    │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

| Tool | Purpose |
|------|---------|
| **Packer** | Build VM templates (golden images) |
| **Terraform** | Provision infrastructure (VMs, networks, etc.) |
| **Ansible** | Configure VMs after provisioning |

---

## Packer: Building Templates

### What Packer Does

Packer automates the creation of VM templates:
1. Creates a VM
2. Boots from ISO
3. Runs automated install (kickstart/preseed)
4. Runs provisioners (scripts, Ansible)
5. Shuts down
6. Converts to template

### Packer Configuration

**Directory structure:**
```
packer/
├── templates/
│   ├── ubuntu-22.04/
│   │   ├── ubuntu-22.04.pkr.hcl
│   │   ├── http/
│   │   │   └── user-data        # Cloud-init autoinstall
│   │   └── scripts/
│   │       ├── setup.sh
│   │       └── cleanup.sh
│   └── rhel-9/
│       ├── rhel-9.pkr.hcl
│       └── http/
│           └── ks.cfg           # Kickstart file
└── variables/
    └── vsphere.pkrvars.hcl
```

### Example: Ubuntu 22.04 Template

**ubuntu-22.04.pkr.hcl:**
```hcl
packer {
  required_plugins {
    vsphere = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/vsphere"
    }
  }
}

# Variables
variable "vcenter_server" {
  type = string
}

variable "vcenter_username" {
  type = string
}

variable "vcenter_password" {
  type      = string
  sensitive = true
}

variable "datacenter" {
  type = string
}

variable "cluster" {
  type = string
}

variable "datastore" {
  type = string
}

variable "network" {
  type = string
}

variable "iso_path" {
  type    = string
  default = "[datastore1] ISO/ubuntu-22.04.3-live-server-amd64.iso"
}

# Source: defines the VM to build
source "vsphere-iso" "ubuntu-22-04" {
  # vCenter connection
  vcenter_server      = var.vcenter_server
  username            = var.vcenter_username
  password            = var.vcenter_password
  insecure_connection = true

  # VM location
  datacenter = var.datacenter
  cluster    = var.cluster
  datastore  = var.datastore

  # VM settings
  vm_name              = "ubuntu-22.04-template-${formatdate("YYYYMMDD", timestamp())}"
  guest_os_type        = "ubuntu64Guest"
  CPUs                 = 2
  RAM                  = 4096
  RAM_reserve_all      = false
  disk_controller_type = ["pvscsi"]
  
  storage {
    disk_size             = 40960
    disk_thin_provisioned = true
  }

  network_adapters {
    network      = var.network
    network_card = "vmxnet3"
  }

  # ISO and boot
  iso_paths = [var.iso_path]
  
  # Cloud-init autoinstall
  cd_content = {
    "meta-data" = ""
    "user-data" = file("${path.root}/http/user-data")
  }
  cd_label = "cidata"

  boot_command = [
    "<wait>e<down><down><down><end>",
    " autoinstall ds=nocloud;",
    "<F10>"
  ]
  boot_wait = "5s"

  # SSH connection for provisioners
  ssh_username = "ubuntu"
  ssh_password = "ubuntu"
  ssh_timeout  = "30m"

  # Shutdown and convert to template
  shutdown_command = "echo 'ubuntu' | sudo -S shutdown -P now"
  convert_to_template = true
}

# Build definition
build {
  sources = ["source.vsphere-iso.ubuntu-22-04"]

  # Run shell scripts
  provisioner "shell" {
    scripts = [
      "${path.root}/scripts/setup.sh",
      "${path.root}/scripts/cleanup.sh"
    ]
    execute_command = "echo 'ubuntu' | sudo -S bash '{{.Path}}'"
  }

  # Or run Ansible
  provisioner "ansible" {
    playbook_file = "${path.root}/../../ansible/playbooks/base-config.yml"
  }
}
```

**http/user-data (cloud-init autoinstall):**
```yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  identity:
    hostname: ubuntu-template
    username: ubuntu
    password: "$6$rounds=4096$xyz$..." # hashed password
  ssh:
    install-server: true
    allow-pw: true
  packages:
    - open-vm-tools
    - curl
    - wget
    - git
  late-commands:
    - curtin in-target --target=/target -- apt-get update
    - curtin in-target --target=/target -- apt-get upgrade -y
```

**scripts/setup.sh:**
```bash
#!/bin/bash
set -e

# Update system
apt-get update
apt-get upgrade -y

# Install common packages
apt-get install -y \
    open-vm-tools \
    curl \
    wget \
    git \
    jq \
    unzip \
    htop \
    vim

# Install Java (for Jenkins agent)
apt-get install -y openjdk-17-jdk

# Create jenkins user
useradd -m -s /bin/bash jenkins
mkdir -p /home/jenkins/.ssh
chown -R jenkins:jenkins /home/jenkins
```

**scripts/cleanup.sh:**
```bash
#!/bin/bash
set -e

# Clean apt cache
apt-get clean
apt-get autoremove -y

# Clear logs
truncate -s 0 /var/log/*.log
truncate -s 0 /var/log/**/*.log 2>/dev/null || true

# Clear machine-id (will be regenerated on first boot)
truncate -s 0 /etc/machine-id

# Clear SSH host keys (will be regenerated)
rm -f /etc/ssh/ssh_host_*

# Clear bash history
unset HISTFILE
rm -f /root/.bash_history
rm -f /home/*/.bash_history

# Clear cloud-init
cloud-init clean --logs

echo "Cleanup complete"
```

### Running Packer

```bash
# Initialize plugins
packer init templates/ubuntu-22.04/

# Validate configuration
packer validate \
  -var-file=variables/vsphere.pkrvars.hcl \
  templates/ubuntu-22.04/

# Build template
packer build \
  -var-file=variables/vsphere.pkrvars.hcl \
  templates/ubuntu-22.04/
```

---

## Terraform: Provisioning VMs

### What Terraform Does

Terraform provisions infrastructure declaratively:
- Define desired state in code
- Terraform figures out how to get there
- Creates, updates, or destroys resources

### Terraform Configuration

**Directory structure:**
```
terraform/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       └── ...
├── modules/
│   └── jenkins-agent/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── shared/
    └── provider.tf
```

### Example: Provision Jenkins Agents

**modules/jenkins-agent/main.tf:**
```hcl
terraform {
  required_providers {
    vsphere = {
      source  = "hashicorp/vsphere"
      version = "~> 2.0"
    }
  }
}

# Data sources - look up existing resources
data "vsphere_datacenter" "dc" {
  name = var.datacenter
}

data "vsphere_compute_cluster" "cluster" {
  name          = var.cluster
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_datastore" "datastore" {
  name          = var.datastore
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_network" "network" {
  name          = var.network
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_virtual_machine" "template" {
  name          = var.template_name
  datacenter_id = data.vsphere_datacenter.dc.id
}

# Resource pool for agents
resource "vsphere_resource_pool" "agent_pool" {
  name                    = var.resource_pool_name
  parent_resource_pool_id = data.vsphere_compute_cluster.cluster.resource_pool_id
  
  cpu_share_level    = "normal"
  memory_share_level = "normal"
}

# Jenkins agent VMs
resource "vsphere_virtual_machine" "agent" {
  count = var.agent_count

  name             = "${var.agent_name_prefix}-${format("%02d", count.index + 1)}"
  resource_pool_id = vsphere_resource_pool.agent_pool.id
  datastore_id     = data.vsphere_datastore.datastore.id
  folder           = var.vm_folder

  num_cpus = var.agent_cpu
  memory   = var.agent_memory
  
  guest_id = data.vsphere_virtual_machine.template.guest_id
  
  # Use template's SCSI type
  scsi_type = data.vsphere_virtual_machine.template.scsi_type

  network_interface {
    network_id   = data.vsphere_network.network.id
    adapter_type = data.vsphere_virtual_machine.template.network_interface_types[0]
  }

  disk {
    label            = "disk0"
    size             = var.agent_disk_size
    thin_provisioned = true
  }

  clone {
    template_uuid = data.vsphere_virtual_machine.template.id

    customize {
      linux_options {
        host_name = "${var.agent_name_prefix}-${format("%02d", count.index + 1)}"
        domain    = var.domain
      }

      network_interface {
        ipv4_address = cidrhost(var.network_cidr, var.ip_start + count.index)
        ipv4_netmask = var.network_netmask
      }

      ipv4_gateway    = var.gateway
      dns_server_list = var.dns_servers
    }
  }

  # Wait for VMware Tools
  wait_for_guest_net_timeout = 5

  # Tags
  tags = var.tags

  lifecycle {
    ignore_changes = [
      annotation,
      clone[0].template_uuid,
    ]
  }
}

# Output the IPs for Ansible inventory
output "agent_ips" {
  value = vsphere_virtual_machine.agent[*].default_ip_address
}

output "agent_names" {
  value = vsphere_virtual_machine.agent[*].name
}
```

**modules/jenkins-agent/variables.tf:**
```hcl
variable "datacenter" {
  description = "vSphere datacenter name"
  type        = string
}

variable "cluster" {
  description = "vSphere cluster name"
  type        = string
}

variable "datastore" {
  description = "Datastore for VMs"
  type        = string
}

variable "network" {
  description = "Network/port group name"
  type        = string
}

variable "template_name" {
  description = "VM template to clone from"
  type        = string
}

variable "resource_pool_name" {
  description = "Name for the resource pool"
  type        = string
  default     = "jenkins-agents"
}

variable "vm_folder" {
  description = "VM folder path"
  type        = string
  default     = "Build Infrastructure/Agents"
}

variable "agent_count" {
  description = "Number of agents to create"
  type        = number
  default     = 3
}

variable "agent_name_prefix" {
  description = "Prefix for agent names"
  type        = string
  default     = "jenkins-agent"
}

variable "agent_cpu" {
  description = "Number of vCPUs per agent"
  type        = number
  default     = 4
}

variable "agent_memory" {
  description = "Memory in MB per agent"
  type        = number
  default     = 8192
}

variable "agent_disk_size" {
  description = "Disk size in GB"
  type        = number
  default     = 100
}

variable "domain" {
  description = "Domain name"
  type        = string
}

variable "network_cidr" {
  description = "Network CIDR for IP calculation"
  type        = string
}

variable "network_netmask" {
  description = "Network netmask bits"
  type        = number
  default     = 24
}

variable "ip_start" {
  description = "Starting IP offset"
  type        = number
}

variable "gateway" {
  description = "Default gateway"
  type        = string
}

variable "dns_servers" {
  description = "DNS servers"
  type        = list(string)
}

variable "tags" {
  description = "vSphere tags to apply"
  type        = list(string)
  default     = []
}
```

**environments/dev/main.tf:**
```hcl
terraform {
  required_version = ">= 1.0"
  
  backend "s3" {
    bucket = "terraform-state"
    key    = "vmware/dev/jenkins-agents.tfstate"
    region = "us-east-1"
  }
}

provider "vsphere" {
  vsphere_server       = var.vcenter_server
  user                 = var.vcenter_username
  password             = var.vcenter_password
  allow_unverified_ssl = true
}

module "jenkins_agents" {
  source = "../../modules/jenkins-agent"

  datacenter    = "DC1"
  cluster       = "Build-Cluster"
  datastore     = "build-agents-ssd"
  network       = "Build-Network"
  template_name = "ubuntu-22.04-jenkins-agent"

  agent_count       = 5
  agent_name_prefix = "dev-agent"
  agent_cpu         = 4
  agent_memory      = 8192
  agent_disk_size   = 100

  domain          = "build.example.com"
  network_cidr    = "10.100.200.0/24"
  ip_start        = 10  # First agent gets .10
  network_netmask = 24
  gateway         = "10.100.200.1"
  dns_servers     = ["10.100.1.10", "10.100.1.11"]
}

# Generate Ansible inventory
resource "local_file" "ansible_inventory" {
  content = templatefile("${path.module}/inventory.tftpl", {
    agents = zipmap(
      module.jenkins_agents.agent_names,
      module.jenkins_agents.agent_ips
    )
  })
  filename = "${path.module}/inventory.ini"
}
```

### Running Terraform

```bash
cd terraform/environments/dev

# Initialize
terraform init

# Plan (see what will change)
terraform plan

# Apply (make changes)
terraform apply

# Destroy (tear down)
terraform destroy
```

---

## Ansible: Configuring VMs

### What Ansible Does

Ansible configures systems after they're provisioned:
- Install packages
- Configure services
- Deploy applications
- Manage users and permissions

### Ansible Configuration

**Directory structure:**
```
ansible/
├── ansible.cfg
├── inventory/
│   ├── dev.ini
│   └── prod.ini
├── playbooks/
│   ├── jenkins-agent.yml
│   └── base-config.yml
├── roles/
│   ├── common/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   └── templates/
│   ├── jenkins-agent/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   └── jenkins-agent.service.j2
│   │   └── vars/
│   │       └── main.yml
│   └── monitoring/
└── group_vars/
    ├── all.yml
    └── jenkins_agents.yml
```

### Example: Configure Jenkins Agents

**playbooks/jenkins-agent.yml:**
```yaml
---
- name: Configure Jenkins Agents
  hosts: jenkins_agents
  become: yes
  
  vars:
    jenkins_url: "https://jenkins.example.com"
    jenkins_agent_workdir: "/home/jenkins/agent"
  
  roles:
    - common
    - jenkins-agent
    - monitoring
```

**roles/common/tasks/main.yml:**
```yaml
---
- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600

- name: Install common packages
  apt:
    name:
      - curl
      - wget
      - git
      - jq
      - unzip
      - htop
      - vim
      - net-tools
      - dnsutils
    state: present

- name: Set timezone
  timezone:
    name: "{{ timezone | default('UTC') }}"

- name: Configure NTP
  apt:
    name: chrony
    state: present

- name: Ensure chrony is running
  service:
    name: chrony
    state: started
    enabled: yes

- name: Configure SSH
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
  loop:
    - { regexp: '^#?PermitRootLogin', line: 'PermitRootLogin no' }
    - { regexp: '^#?PasswordAuthentication', line: 'PasswordAuthentication no' }
  notify: restart sshd
```

**roles/jenkins-agent/tasks/main.yml:**
```yaml
---
- name: Create jenkins user
  user:
    name: jenkins
    shell: /bin/bash
    home: /home/jenkins
    create_home: yes

- name: Create agent directory
  file:
    path: "{{ jenkins_agent_workdir }}"
    state: directory
    owner: jenkins
    group: jenkins
    mode: '0755'

- name: Install Java
  apt:
    name: openjdk-17-jdk
    state: present

- name: Download Jenkins agent JAR
  get_url:
    url: "{{ jenkins_url }}/jnlpJars/agent.jar"
    dest: /home/jenkins/agent.jar
    owner: jenkins
    group: jenkins
    mode: '0644'
  register: agent_jar

- name: Install build tools
  apt:
    name:
      - maven
      - gradle
      - nodejs
      - npm
      - docker.io
    state: present

- name: Add jenkins to docker group
  user:
    name: jenkins
    groups: docker
    append: yes

- name: Deploy SSH keys for Git
  authorized_key:
    user: jenkins
    key: "{{ lookup('file', 'files/jenkins_deploy_key.pub') }}"
    state: present

- name: Configure Git
  become_user: jenkins
  git_config:
    name: "{{ item.name }}"
    value: "{{ item.value }}"
    scope: global
  loop:
    - { name: 'user.name', value: 'Jenkins Agent' }
    - { name: 'user.email', value: 'jenkins@example.com' }

- name: Deploy Jenkins agent service
  template:
    src: jenkins-agent.service.j2
    dest: /etc/systemd/system/jenkins-agent.service
    mode: '0644'
  notify: restart jenkins-agent

- name: Enable Jenkins agent service
  systemd:
    name: jenkins-agent
    enabled: yes
    daemon_reload: yes
```

**roles/jenkins-agent/templates/jenkins-agent.service.j2:**
```ini
[Unit]
Description=Jenkins Agent
After=network.target

[Service]
Type=simple
User=jenkins
WorkingDirectory={{ jenkins_agent_workdir }}
ExecStart=/usr/bin/java -jar /home/jenkins/agent.jar \
    -jnlpUrl {{ jenkins_url }}/computer/{{ inventory_hostname }}/jenkins-agent.jnlp \
    -secret {{ jenkins_agent_secret }} \
    -workDir {{ jenkins_agent_workdir }}
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**roles/jenkins-agent/handlers/main.yml:**
```yaml
---
- name: restart jenkins-agent
  systemd:
    name: jenkins-agent
    state: restarted
    daemon_reload: yes
```

### Running Ansible

```bash
# Test connectivity
ansible -i inventory/dev.ini jenkins_agents -m ping

# Run playbook (dry run)
ansible-playbook -i inventory/dev.ini playbooks/jenkins-agent.yml --check

# Run playbook
ansible-playbook -i inventory/dev.ini playbooks/jenkins-agent.yml

# Run on specific hosts
ansible-playbook -i inventory/dev.ini playbooks/jenkins-agent.yml --limit dev-agent-01

# Run specific tags
ansible-playbook -i inventory/dev.ini playbooks/jenkins-agent.yml --tags "java,build-tools"
```

---

## Putting It All Together

### Complete Workflow

```
1. Packer builds template
   └── Creates: ubuntu-22.04-jenkins-agent template

2. Terraform provisions VMs
   └── Creates: dev-agent-01, dev-agent-02, dev-agent-03
   └── Outputs: Ansible inventory

3. Ansible configures VMs
   └── Installs: Java, build tools, Jenkins agent
   └── Configures: Services, users, SSH

4. VMs register with Jenkins
   └── Ready for builds
```

### CI/CD Pipeline for Infrastructure

```yaml
# .gitlab-ci.yml or Jenkinsfile concept
stages:
  - validate
  - build-template
  - provision
  - configure
  - test

validate:
  stage: validate
  script:
    - packer validate templates/
    - terraform validate
    - ansible-playbook --syntax-check playbooks/

build-template:
  stage: build-template
  script:
    - packer build templates/ubuntu-22.04/
  when: manual  # Only rebuild templates when needed

provision:
  stage: provision
  script:
    - cd terraform/environments/dev
    - terraform init
    - terraform apply -auto-approve

configure:
  stage: configure
  script:
    - ansible-playbook -i terraform/environments/dev/inventory.ini playbooks/jenkins-agent.yml

test:
  stage: test
  script:
    - ./scripts/test-agents.sh  # Verify agents are working
```

---

## Best Practices

### Version Control Everything
```
infrastructure/
├── packer/
├── terraform/
├── ansible/
└── README.md
```

### Use Variables and Secrets Management
- Never hardcode passwords
- Use Vault, AWS Secrets Manager, or similar
- Separate variables per environment

### Test Before Production
- Build templates in dev first
- Test Terraform plans before apply
- Use Ansible check mode

### Document Your Automation
- README in each directory
- Comments in code
- Runbooks for common tasks

---

## What's Next?

Next file: Troubleshooting Guide—when things go wrong.
