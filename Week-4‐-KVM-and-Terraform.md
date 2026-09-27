# Prebuilt qcow2 Image

Instead of downloading ISOs and running installers, this module uses pre-built qcow2 images. A qcow2 file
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


Right after writing all your files, run `terraform init`. You should be running this anything there is a new projectm add or update a provider on the cofiguration files, or when you add or modify a block.

<img width="997" height="270" alt="image" src="https://github.com/user-attachments/assets/f1274196-7384-4514-b612-d9b17da1ab04" />



After this, you should have a pretty big block all ready to apply. 

The command `terraform plan -var "student_name=victoria" will give you the resource actions and a list of everything that Terraform will apply once you run apply.

<img width="1636" height="955" alt="image" src="https://github.com/user-attachments/assets/3677cea4-1317-4a67-958e-80e459e64389" />


After this, you should run `terraform apply -var "student_name=victoria"

This will give you again, a list of all actions that are going to be performed. It will prompt you if you want to proceed. You should enter "yes"

<img width="978" height="922" alt="image" src="https://github.com/user-attachments/assets/e780111f-b0d1-458e-b708-8f0142f9af99" />

## Terrform Init

<img width="783" height="330" alt="image" src="https://github.com/user-attachments/assets/a45f80fa-e763-41f7-90f0-b190244126d9" />




# Troubleshooting

* One issue I had during this specific lab was the disk space. I ended up running the apply command before giving myself more space. It had been downloading about 50 minutes before it had stopped, saying there was no more disk space.

<img width="986" height="1074" alt="image" src="https://github.com/user-attachments/assets/2b8bcbef-37a8-4baf-90dd-e2d0ade04d89" />


<img width="1568" height="533" alt="image" src="https://github.com/user-attachments/assets/822659c6-7b56-483c-94f4-65a573cd78ad" />

After that, I noticed a new log within the files. There was an errored tf file within the directory now.

<img width="990" height="86" alt="image" src="https://github.com/user-attachments/assets/61d5c72a-d5a0-416a-a68e-850e3f61c401" />


It had nothing within the file, so I ended up removing it.

For more space, I ran the command:

`sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg--1-ubuntu--lv 2>&1 && sudo resize2fs /dev/mapper/ubuntu--vg--1-ubuntu--lv`



# Plan & Apply

Ran `terraform plan` and it had taken about an hour to fully copy. 


<img width="1102" height="486" alt="image" src="https://github.com/user-attachments/assets/c8943b52-f0a8-41a4-a970-3a86c49cf360" />


# VM Boot and Access

I had rebooted the VM to keep it in a healthy state. I used `virsh list --all` with showed that victoria-dc1 was shut off after apply had completed, so I started it manually using `virsh start victoria-dc1`.

I had issues with the RDP connection attempt. I could not connect to it with ssh, as I got consistent errors with them. 

<img width="810" height="672" alt="image" src="https://github.com/user-attachments/assets/bd50934f-ccb6-489d-b0ff-4ac42b414125" />

I went with using virt-viewer. 


## What is virt-viewer?

Virt viewer is a software tool that is used to display the graphical console of a VM. It is an open source software.


Once downloaded, confirm what your Spice port is. It is able to change when the VM reboots.

With `virsh domdisplay victoria-dc1` you will be able to see your spice port

<img width="711" height="431" alt="image" src="https://github.com/user-attachments/assets/e32f4591-5b81-4b7e-90e3-cf11875b0805" />

Once you have this, open remote viewer from the Start menu, and when it asks for a connection address, you put in your Spice address. In my case, I would put `spice://localhost:5901`

<img width="257" height="505" alt="image" src="https://github.com/user-attachments/assets/a7c663e7-c886-44b8-b333-28647bc09e94" />

After that you just hit "connect".

**In order to have successful connection, you must connect with both ports.**

<img width="819" height="21" alt="image" src="https://github.com/user-attachments/assets/3477125e-35f8-4836-a5f4-29b16a6bbaee" />




<img width="1758" height="808" alt="image" src="https://github.com/user-attachments/assets/9ddb9076-4d8e-4235-adc0-9f3d94bc1259" />


A successful login looks like this.

After more investigation, the remote desktop option is disabled. 



You can enter 7 from the main menu, and it will prompt if you want to enable the Remote Desktop. Choose to enable,  and I went for 1 under this option.

<img width="941" height="495" alt="image" src="https://github.com/user-attachments/assets/092731f9-2cac-48ec-9807-3bdcbce12f1b" />



Once this is done, open RDP.
 

Enter  the credentials 

<img width="389" height="395" alt="image" src="https://github.com/user-attachments/assets/28fa7577-fd51-47f5-bb4b-9595f7d7903b" />


Once you hit enter, you get into a new menu with the VM there. Since you are logged in through Administrator with RDP, you do not need to enter credentials within the VM.

<img width="1486" height="658" alt="image" src="https://github.com/user-attachments/assets/b7092cdd-7685-4f72-9585-83a72ec2f763" />



# Git push

<img width="1133" height="242" alt="image" src="https://github.com/user-attachments/assets/5733ea03-3f11-46a5-ab5b-55c16651b641" />


Git push is completed and successful.

# Terraform destroy


Run `terraform init` along with `terraform state list`

<img width="1120" height="389" alt="image" src="https://github.com/user-attachments/assets/a682541d-73b6-4a24-99a9-3ba2979aee1a" />


The `state list` command confirms that terraform_data.disk and libvirt_domain.windows_server is in there. 

## Running destroy

Running `terraform destroy` will first give you a lost of everything about to be destroyed. It will also prompt you similarly to before, and you will type out yes to confirm the destroy.


<img width="832" height="142" alt="image" src="https://github.com/user-attachments/assets/9651ed50-7167-4a58-8ef6-c8f21a4b7af0" />


For confirmation, run `sudo virsh list --all`. 


<img width="1234" height="253" alt="image" src="https://github.com/user-attachments/assets/9f148a34-28e4-4a74-9ace-663982860b6f" />


What did you like most about this exercise?

I enjoyed opening the VM, and playing around with it and getting to fix the RDP issue.

What did you like least about the excercise?

I was pretty neutral on this lab but if I had to choose, playing around with the configuration files.