### KVM/QEMU Stack 

# Check if KVM Modules are loaded

<img width="480" height="90" alt="image" src="https://github.com/user-attachments/assets/17b41eec-3a13-4456-bbba-df9181ac060d" />


# Check Processor virtualization support 

<img width="1912" height="368" alt="image" src="https://github.com/user-attachments/assets/dbdd95e9-7c8c-4b28-b3e4-b4e4bfbae716" />

# Update the package index and install KVM packages

`sudo apt update`

`sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \
bridge-utils virtinst virt-manager cockpit cockpit-machines`

# Add your user to the libvirt group

`sudo usermod -aG libvirt $USER`

`sudo usermod -aG kvm $USER`

# Verify if the user had joined the groups

# Download the virt-install

<img width="960" height="413" alt="image" src="https://github.com/user-attachments/assets/734198e9-a19f-40c1-a867-c2d7b44dac6c" />

While downloading the first time around, I had initially done the regular 40 gigs. Once I had done the +10 gigs, the virtual machine had broken. I'm unsure why but it seemed to work with the regular 50 gigs here.

<img width="483" height="612" alt="image" src="https://github.com/user-attachments/assets/86edb55a-f41b-4ee8-b4ef-84d96d0bf322" />



# Docker Install

## Images vs Container

A docker image is a read only template containing the application cp=ide, runtime, libraries and dependencies needed to run a container. Images are built in layers, each layer representing a set of file system changes. Images are immutable- once built, they do not changed





