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

<img width="575" height="44" alt="image" src="https://github.com/user-attachments/assets/06003821-556d-41e1-b401-a0f2822b3cdb" />


#Useful tips

## Underneath is all commands to hepl with lifecycle commands.

### All virsh VM commands

 
Start a vm

`virsh start victoria-server`

Graceful shutdown ( (Sends ACPI signal, waits for guest OS to shut down)

`virsh shutdown victoria-server`

Force stop (equivalent to pulling the power cord) 

`virsh destroy victoria-server`

Suspend (pause, state saved to memory_

` virsh suspend victoria-server`

#Resume from suspend 

`virsh resume victoria-server`


# **Deliverables**

Shows the servers turning off and on again successfully.

<img width="862" height="612" alt="image" src="https://github.com/user-attachments/assets/caff4a13-2561-45f0-bfab-e4e9cb720a08" />





