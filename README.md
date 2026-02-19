# Terraform Proxmox Modules

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6-purple?logo=terraform)
![Proxmox](https://img.shields.io/badge/Proxmox-VE%208.x-orange?logo=proxmox)
![License](https://img.shields.io/badge/License-MIT-green)
![CI](https://img.shields.io/badge/CI-Passing-brightgreen)

Reusable Terraform modules for Proxmox VE infrastructure management. Provision virtual machines, LXC containers, templates, storage, and networking with Infrastructure as Code best practices.

## Table of Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Modules](#modules)
- [k3s Cluster Example](#k3s-cluster-example)
- [Cloud-Init Support](#cloud-init-support)
- [Configuration](#configuration)
- [Terraform Cloud Integration](#terraform-cloud-integration)
- [Contributing](#contributing)
- [License](#license)

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   Proxmox VE Cluster                     │
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Node 1    │  │   Node 2    │  │   Node 3    │     │
│  │  ┌───────┐  │  │  ┌───────┐  │  │  ┌───────┐  │     │
│  │  │  VMs  │  │  │  │  VMs  │  │  │  │  VMs  │  │     │
│  │  └───────┘  │  │  └───────┘  │  │  └───────┘  │     │
│  │  ┌───────┐  │  │  ┌───────┐  │  │  ┌───────┐  │     │
│  │  │  LXC  │  │  │  │  LXC  │  │  │  │  LXC  │  │     │
│  │  └───────┘  │  │  └───────┘  │  │  └───────┘  │     │
│  │  Storage:   │  │  Storage:   │  │  Storage:   │     │
│  │  local-lvm  │  │  local-lvm  │  │  local-lvm  │     │
│  │  ceph       │  │  ceph       │  │  ceph       │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                          │
│  Network: vmbr0 (Bridge) ── VLAN 10, 20, 30            │
└──────────────────────────────────────────────────────────┘
```

## Prerequisites

- [Terraform](https://www.terraform.io/downloads) >= 1.6.0
- Proxmox VE >= 7.0 (tested on 8.x)
- Proxmox API token with appropriate permissions
- Cloud-init ready templates (for VM module)

## Project Structure

```
terraform-proxmox-modules/
├── modules/
│   ├── vm/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── versions.tf
│   │   ├── cloud-init.tf
│   │   └── README.md
│   ├── lxc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── versions.tf
│   │   └── README.md
│   ├── template/
│   │   └── ...
│   ├── storage/
│   │   └── ...
│   ├── network/
│   │   └── ...
│   └── cluster/
│       └── ...
├── examples/
│   ├── simple-vm/
│   │   └── main.tf
│   ├── k3s-cluster/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── cloud-init/
│   │       ├── server.yaml
│   │       └── agent.yaml
│   └── lxc-fleet/
│       └── main.tf
├── .gitignore
└── README.md
```

## Quick Start

```hcl
module "web_server" {
  source = "./modules/vm"

  name        = "web-server-01"
  target_node = "pve1"
  template    = "ubuntu-22.04-template"

  cores  = 2
  memory = 4096

  disk = {
    size    = "32G"
    storage = "local-lvm"
  }

  network = {
    bridge = "vmbr0"
    vlan   = 10
  }

  cloud_init = {
    user     = "admin"
    ssh_keys = [file("~/.ssh/id_ed25519.pub")]
  }
}
```

## Modules

| Module | Description | Key Features |
|--------|-------------|-------------|
| **vm** | Virtual machine provisioning | Cloud-init, CPU/RAM/Disk config, VLAN support, HA settings |
| **lxc** | LXC container management | Unprivileged containers, bind mounts, resource limits |
| **template** | VM/CT template creation | ISO upload, template conversion, cloud-init base images |
| **storage** | Storage pool configuration | LVM, ZFS, Ceph, NFS, directory storage |
| **network** | Network bridges and VLANs | Linux bridges, OVS bridges, VLAN configuration |
| **cluster** | Cluster-level resources | HA groups, resource pools, replication |

## k3s Cluster Example

```hcl
module "k3s_servers" {
  source   = "./modules/vm"
  count    = 3

  name        = "k3s-server-${count.index + 1}"
  target_node = element(["pve1", "pve2", "pve3"], count.index)
  template    = "ubuntu-22.04-template"
  cores       = 4
  memory      = 8192
  disk        = { size = "50G", storage = "local-lvm" }

  cloud_init = {
    user      = "k3s"
    ssh_keys  = [file("~/.ssh/id_ed25519.pub")]
    user_data = templatefile("cloud-init/server.yaml", {
      token      = var.k3s_token
      server_ip  = "10.0.10.10"
      node_index = count.index
    })
  }
}

module "k3s_agents" {
  source   = "./modules/vm"
  count    = 3

  name        = "k3s-agent-${count.index + 1}"
  target_node = element(["pve1", "pve2", "pve3"], count.index)
  template    = "ubuntu-22.04-template"
  cores       = 4
  memory      = 16384
  disk        = { size = "100G", storage = "local-lvm" }

  cloud_init = {
    user      = "k3s"
    ssh_keys  = [file("~/.ssh/id_ed25519.pub")]
    user_data = templatefile("cloud-init/agent.yaml", {
      token     = var.k3s_token
      server_ip = module.k3s_servers[0].ip_address
    })
  }
}
```

See [examples/k3s-cluster/](examples/k3s-cluster/) for the complete working example.

## Cloud-Init Support

```hcl
cloud_init = {
  user         = "admin"
  password     = var.vm_password
  ssh_keys     = [var.ssh_public_key]
  ip_config    = "ip=10.0.10.100/24,gw=10.0.10.1"
  nameserver   = "10.0.10.1"
  searchdomain = "lab.local"
  user_data    = file("cloud-init/custom.yaml")
}
```

## Configuration

```hcl
provider "proxmox" {
  pm_api_url          = "https://proxmox.example.com:8006/api2/json"
  pm_api_token_id     = "terraform@pam!terraform"
  pm_api_token_secret = var.proxmox_api_token
  pm_tls_insecure     = false
}
```

## Terraform Cloud Integration

```hcl
terraform {
  cloud {
    organization = "my-org"
    workspaces {
      name = "proxmox-infrastructure"
    }
  }
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new modules
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
