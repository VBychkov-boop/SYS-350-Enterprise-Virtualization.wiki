# Setup and Providers

Make a new directory for this project

`mkdir -p ~/enterprise-build`

And continue to make files `main.tf` and `terraform.tfvars`.


# Terraform Block

Navigate to main.tf , and write this as the terraform block first. Along with this, put in the student_name variable.

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
}

provider "libvirt" {
  uri = "qemu:///system"
}
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```


Along with this, dont forget to make the `.gitignore.`


```
# .gitignore
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.jso
```

Create the gitignore before your first apply. This is so that it is kept student specifici, and generated files out of Git.


Continue to run `terraform init` once. This downloads both provider plugins, and creates the lockfile.

If successful, it will tell you as such: 

<img width="832" height="331" alt="image" src="https://github.com/user-attachments/assets/aac4c806-8272-4d38-b0b4-5c84188a9654" />

# Variables and Control Panel

With Phase 2, we can continue to add new variable and locals onto main.tf. These are going to be a couple of new variables.


## Services variable

This variable is for the Docker services on the host. You can just paste it and add it onto the main.tf file.

```
# main.tf: Phase 2, variables and locals
variable "services" {
description = "Docker services on the host. Key = short name (gitea, wordpress)."
type = map(object({
image = string
network = string
ports = optional(list(object({
internal = number
external = number
})), [])
env = optional(map(string), {})
}))
default = {}
}
```

## The vms Variable

Each key in the `vms` variable is a full domain name, and yuou need to prefix it with your student name in `tfvars`. The `os field` sellects an OS profile pulled from locals. Memory and vCPU are optional overrides.

```
variable "vms" {
description = "KVM virtual machines. Key = domain name (prefix with student_name)."
type = map(object({
os = string
memory_mb = optional(number)
vcpu = optional(number)
}))
default = {}
validation {
condition = alltrue([
for v in values(var.vms) :
contains(["win-server", "win11", "ubuntu-server"], v.os)
])
error_message = "OS must be one of: win-server, win11, ubuntu-server"
}
}
```

## Network and Port Isolation

 Docker networks are created a list of segment names. The KVM side uses a NAT network whose subnet third ocet is set per student, so two students do not collide. I am working with the student B options.


The `services` variable

```
variable "services" {
  description = "Docker services on the host. Key = short name (gitea, wordpress)."
  type = map(object({
    image   = string
    network = string
    ports = optional(list(object({
      internal = number
      external = number
    })), [])
    env = optional(map(string), {})
  }))
  default = {}
}
```

The vms variables

```
variable "vms" {
  description = "KVM virtual machines. Key = domain name (prefix with student_name)."
  type = map(object({
    os        = string
    memory_mb = optional(number)
    vcpu      = optional(number)
  }))
  default = {}

  validation {
    condition = alltrue([
      for v in values(var.vms) :
      contains(["win-server", "win11", "ubuntu-server"], v.os)
    ])
    error_message = "OS must be one of: win-server, win11, ubuntu-server"
  }
}
```


Step 3: Networks, `corp_octet` and image path variables.

```
variable "networks" {
  description = "Docker network segments. Each becomes student_name-NAME-net"
  type        = list(string)
  default     = ["devops", "internal", "web"]
}

variable "corp_octet" {
  description = "Third octet of the KVM NAT subnet. Student A: 50. Student B: 51."
  type        = number
  default     = 50
  validation {
    condition     = var.corp_octet >= 1 && var.corp_octet <= 254
    error_message = "corp_octet must be between 1 and 254."
  }
}

variable "cloud_image_path" {
  description = "Path to the Ubuntu cloud image on the hypervisor host"
  type        = string
  default     = "/opt/images/ubuntu-26.04-server-cloudimg-amd64.img"
}

variable "win_server_image_path" {
  description = "Path to the golden Windows Server qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/windows-server-2022.qcow2"
}

variable "win11_image_path" {
  description = "Path to the golden Windows 11 qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/aliyah-win11.qcow2"
}
```


`locals` block

```
locals {
  os_defaults = {
    win-server = {
      image      = var.win_server_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    win11 = {
      image      = var.win11_image_path
      vcpu       = 4
      memory_mb  = 4096
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    ubuntu-server = {
      image      = var.cloud_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "virtio"
      disk_dev   = "vda"
      nic        = "virtio"
      uefi       = false
      loader     = null
      nvram_tmpl = null
      cloud_init = true
    }
  }

  vms = { for name, cfg in var.vms : name => {
    os         = cfg.os
    image      = local.os_defaults[cfg.os].image
    memory     = (coalesce(cfg.memory_mb, local.os_defaults[cfg.os].memory_mb)) * 1024
    vcpu       = coalesce(cfg.vcpu, local.os_defaults[cfg.os].vcpu)
    disk_bus   = local.os_defaults[cfg.os].disk_bus
    disk_dev   = local.os_defaults[cfg.os].disk_dev
    nic        = local.os_defaults[cfg.os].nic
    uefi       = local.os_defaults[cfg.os].uefi
    loader     = local.os_defaults[cfg.os].loader
    nvram_tmpl = local.os_defaults[cfg.os].nvram_tmpl
    cloud_init = local.os_defaults[cfg.os].cloud_init
  } }
}
```


Here is what your main.tf block should look like after adding all these new blocks:

<img width="1157" height="958" alt="image" src="https://github.com/user-attachments/assets/73000668-91e4-452d-bd14-a8ca218c959b" />

<img width="956" height="991" alt="image" src="https://github.com/user-attachments/assets/5e599c04-65e5-4ec5-a763-f20d71731020" />


# `terraform.tfvars`

Opem terraform.tfvars and add, 

```
student_name = "victoria"

networks   = ["devops", "internal", "web"]
corp_octet = 51
```

I am using `corp_octet = 51` here as I am student B, so it will not clash with my partners.


<img width="1079" height="253" alt="image" src="https://github.com/user-attachments/assets/4e1f12fd-ff09-433e-be54-9420b0d06937" />


After all this, continue to run `terraform validate` to make sure the configuration is actually valid.

A successful return will look like this:

<img width="511" height="48" alt="image" src="https://github.com/user-attachments/assets/baf90957-308f-4675-835f-edb8cb69800d" />



# Docker Networks and Gitea

## Append `docker_network` resource into `main.tf`

resource "docker_network" "segment" {
  for_each = toset(var.networks)

  name   = "${var.student_name}-${each.value}-net"
  driver = "bridge"
}

## Append the `docker_container` into `main.tf`

```
resource "docker_container" "service" {
  for_each = var.services

  name  = "${var.student_name}-${each.key}"
  image = each.value.image

  networks_advanced {
    name = "${var.student_name}-${each.value.network}-net"
  }

  dynamic "ports" {
    for_each = each.value.ports
    content {
      internal = ports.value.internal
      external = ports.value.external
    }
  }

  env = [for k, v in each.value.env : "${k}=${v}"]

  restart = "unless-stopped"
}
```

## Add Gitea into `terraform.tfvars

```
services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports = [
      { internal = 3000, external = 4000 }
    ]
  }
}
```

`external = 4000` is the student B port.


Continue with plan and apply.

With plan, you should see 4 sources to add. 

<img width="1269" height="238" alt="image" src="https://github.com/user-attachments/assets/205d5cfd-26ff-4753-b0c6-078540f2dce8" />


If everything looks good, proceed with `terraform apply`


It will prompt you to confirm with the apply, and you can type yes. 

<img width="1107" height="204" alt="image" src="https://github.com/user-attachments/assets/4b0569a8-ac5f-4f99-b5e0-97db7fc75aad" />


### Verification

Check for the containers running with:

`docker ps ~-format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"`

You should see gittea up and running now

<img width="1023" height="108" alt="image" src="https://github.com/user-attachments/assets/a463f168-f74f-4183-9d19-837f7d7861fd" />


Verify that all 3 networks are there:

`docker network ls --filter name=victoria`

<img width="898" height="118" alt="image" src="https://github.com/user-attachments/assets/db6f7651-d9ce-4ff9-8d5a-b8394719f2f0" />


# Wordpress and MySQL

Update the `services` block within `terraform.tfvars` to add MySQL and Wordpress with Gitea.

This is what it should look like after updating it: 


<img width="451" height="669" alt="image" src="https://github.com/user-attachments/assets/7e6a3b74-d14b-4774-bc63-286c2484f9c9" />


After the change, save it and then run `terraform apply.`

It should confirm with 2 to add the new services with MySQL and Wordpress added. 

<img width="1134" height="272" alt="image" src="https://github.com/user-attachments/assets/dc97468c-f27d-4bd7-bfe4-e5a3937052c9" />

Confirm with:

`docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"`

<img width="919" height="157" alt="image" src="https://github.com/user-attachments/assets/103eaf42-b142-4f7e-b8bf-4d5a61702050" />


# Apply the pattern to the remaining services

Use the same pattern to add a couple of more service. Add it into `terraform.tfvars`


<img width="707" height="507" alt="image" src="https://github.com/user-attachments/assets/a2e75bbe-2626-42df-ad54-53d7b7b770e0" />

Since I am student B, instead of running them om ports 3001-3007, I am using 4001-4007


Run `terraform apply` and there will be 4 to add now.

<img width="1240" height="679" alt="image" src="https://github.com/user-attachments/assets/81fdaeb1-0869-4284-932e-9e73f88479a0" />


Verify again:

<img width="881" height="223" alt="image" src="https://github.com/user-attachments/assets/4c8465f4-ee8a-4e98-9629-f5d9af1db1d1" />

# Uptime Kuma & Portainer

For my two self hosted apps, I chose Uptime Kuma and Portainer.

* Uptime Kuma is a service monitoring dashboards, and you can add all other services to watch the status in real time. I can use it to monitor Gitea, Wordpress, and whatever other service.  

* Portainer is a full Docker management UI, so I can see and manage all containers from a browser instead of the command line.


Add them under the `services` map within `terraform.tfvars` , but before the closing } of the map/

<img width="787" height="322" alt="image" src="https://github.com/user-attachments/assets/b1b15642-263c-47ec-9d88-d41d13ad73d3" />


Save it, then run `terraform apply`, and it'll prompt 2 to add.

<img width="684" height="132" alt="image" src="https://github.com/user-attachments/assets/9d7465f0-c4d4-4517-b6d4-04a24b607fa5" />



# KVM VMs and Clout-Init

In `main.tf`, add the following:

```
resource "libvirt_network" "corp" {
  name      = "${var.student_name}-corp-lan"
  autostart = true
  forward = {
    mode = "nat"
  }
  ips = [{
    address = "192.168.${var.corp_octet}.1"
    prefix  = 24
    family  = "ipv4"
    dhcp = {
      ranges = [{
        start = "192.168.${var.corp_octet}.100"
        end   = "192.168.${var.corp_octet}.254"
      }]
    }
  }]
}
```

Append the TLS keypair resource

```
resource "tls_private_key" "deploy" {
  algorithm = "ED25519"
}

output "deploy_private_key_pem" {
  value     = tls_private_key.deploy.private_key_pem
  sensitive = true
}
```

Append the clout-init disk and Ubuntu volumes

```
resource "libvirt_cloudinit_disk" "init" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-cloudinit.iso"

  user_data = templatefile("${path.module}/cloud-init-server.yaml", {
    hostname       = each.key
    student_name   = var.student_name
    ssh_public_key = tls_private_key.deploy.public_key_openssh
  })

  meta_data = yamlencode({
    instance-id    = "${each.key}-cloudinit"
    local-hostname = each.key
  })
}

resource "libvirt_volume" "ubuntu_base" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name = "${each.key}-base.qcow2"
  pool = "default"
  target = {
    format = { type = "qcow2" }
  }
  create = {
    content = {
      url = each.value.image
    }
  }
}

resource "libvirt_volume" "vm_disk" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name     = "${each.key}.qcow2"
  pool     = "default"
  capacity = 21474836480
  target = {
    format = { type = "qcow2" }
  }
  backing_store = {
    path   = libvirt_volume.ubuntu_base[each.key].path
    format = { type = "qcow2" }
  }
}
```

Append the Windows domain resource

```
resource "libvirt_domain" "windows" {
  for_each = { for k, v in local.vms : k => v if v.uefi }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  features = {
    acpi = true
    apic = {}
    smm  = { state = "on" }
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    firmware     = "efi"
    loader       = each.value.loader
    loader_readonly = "yes"
    loader_type  = "pflash"
    loader_format = "raw"
    nv_ram = {
      nv_ram          = "/var/lib/libvirt/qemu/nvram/${each.key}_VARS.fd"
      template        = each.value.nvram_tmpl
      template_format = "raw"
      format          = "raw"
    }
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [{
      source = {
        file = {
          file = "/var/lib/libvirt/images/${each.key}.qcow2"
        }
      }
      driver = { type = "qcow2" }
      target = {
        dev = each.value.disk_dev
        bus = each.value.disk_bus
      }
    }]
    interfaces = [{
      model = { type = each.value.nic }
      source = {
        network = { network = libvirt_network.corp.name }
      }
    }]
    graphics = [{
      vnc = { auto_port = true }
    }]
    serials   = [{ type = "pty" }]
    consoles  = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [terraform_data.windows_disk]
}
```

Append the Ubuntu Domain Resource

```
resource "libvirt_domain" "ubuntu" {
  for_each = { for k, v in local.vms : k => v if v.cloud_init }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  features = {
    acpi = true
    apic = {}
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "default"
            volume = libvirt_volume.vm_disk[each.key].name
          }
        }
        driver = { type = "qcow2" }
        target = {
          dev = each.value.disk_dev
          bus = each.value.disk_bus
        }
      },
      {
        source = {
          file = {
            file = libvirt_cloudinit_disk.init[each.key].path
          }
        }
        target = {
          dev = "sdb"
          bus = "sata"
        }
        device = "cdrom"
      }
    ]
    interfaces = [{
      model = { type = each.value.nic }
      source = {
        network = { network = libvirt_network.corp.name }
      }
    }]
    graphics = [{
      vnc = { auto_port = true }
    }]
    serials  = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [
    libvirt_volume.vm_disk,
    libvirt_cloudinit_disk.init
  ]
}
```


After all of those are added, run `terraform validate`

