# Prebuilt qcow2 Image

Istead of downloading ISOs and running installers, this module uses pre-built qcow2 images. A qcow2 file
is a complete VM disk image. It boots immediately with no installation step. The OS, drivers, user accounts,
and default configuration are already baked in.


# Enviornment Setup

Before proceeding with any code, I need to confirm everything is prepared.


| Check | Command | Result |
| --- | --- | --- |
| KVM acceleration | `kvm-ok` | Output should be "KVM acceleration can be used" |
| libvirtd running | systemctl status libvirtd 2 | Active(running) |
| Terraform installed | `systemctl status libvirtd` | the version its running on |
| Ram available| `free -h` | Whats available |
| Disk space available| df -h | whats available |




# Downloading the base image

Downloaded the Windows Server 2025 wcow2 image to the location, which is seperate from the libvirt storage pool

```
sudo mkdir -p /opt/images
sudo wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2
```


Make a new directory dedicated for this VM instead of reusing old enviornments

`
mkdir ~/windows-server
cd ~/windows-server
`


## Building main.tf

The provider block:

```
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

The provider block configures a specific provider plugin, whiuich allows Terraform to external APIs and also cloud platforms. Cloud platforms include but not limited to A2WS, GCP, and Azure.



## Variables

Added four variables with defaults, with one for the required variable (student_name) input validation

```
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "cpu_cores" {
  description = "Number of CPU cores"
  type        = number
  default     = 4
}

variable "ram_size" {
  description = "RAM in KiB (2097152 = 2 GB)"
  type        = number
  default     = 2097152
}

variable "image_path" {
  description = "URL or path to the qcow2 base image"
  type        = string
  default     = "/opt/images/win2k25.qcow2"
}

variable "vm_name" {
  description = "Name of the virtual machine"
  type        = string
  default     = "dc1"
}
```

`studnet_name` Intentionally has no default. It is passed at runtime so multiple students can share the same host (like in our classes case) without colloding on the VM names. 

I made a `terraform.tfvars` file:

`student_name = "victoria"`


## Disky Copy Resource

Since Windows qcow2 images can not be pulled by the URL in the same way Ubuntu cloud image was, iI used a terraform_data resource with local-exec provisioners to copy the already downloaded image into the libvirts storage pool.

```
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }

  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
```


## VM Domain Resource


```
resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  features = {
    acpi = true
    apic = {}
  }

  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = {
          type = "qcow2"
        }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]

    interfaces = [
      {
        source = {
          network = {
            network = "default"
          }
        }
        model = {
          type = "e1000e"
        }
      }
    ]

    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]

    serials = [
      {
        type = "pty"
      }
    ]

    consoles = [
      {
        type = "pty"
        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }

  depends_on = [
    terraform_data.disk
  ]
}
```

The main difference between this and Module 2 Libirt configurations

* uses libvirt's build in default NAT network, instead of a custom libvirt network

* Uses the default storage pool instead of a custom pool

* Graphics use spice instead of vnc, which is better for performance.

## Outputs 

```
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}

output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```



