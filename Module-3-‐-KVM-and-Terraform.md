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