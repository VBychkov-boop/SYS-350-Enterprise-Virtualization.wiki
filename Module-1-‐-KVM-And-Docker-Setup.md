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



virt-install

<img width="938" height="482" alt="image" src="https://github.com/user-attachments/assets/b289fc82-ec05-4dde-82cb-43a3fb729bf1" />


image resize before it threw me into the hardware boot options

<img width="933" height="117" alt="image" src="https://github.com/user-attachments/assets/fc08108b-e883-44fd-8552-6bb94daf3ae7" />


Snapshots & Recovery

<img width="967" height="725" alt="image" src="https://github.com/user-attachments/assets/e38b0718-4575-466a-bd65-f846fe1cb4b6" />

<img width="952" height="632" alt="image" src="https://github.com/user-attachments/assets/a0a8261b-0bdb-4ebb-9162-1409bc7ae629" />






# Commands I explored while having trouble

I had an issue during this lab is resizing my disk. My virtual machine had started itself in the OVMF firmware setup. It had no been able to see the configuration files I had made initially. To confirm this, I had went into boot options to see nothing was there. 


<img width="853" height="467" alt="image" src="https://github.com/user-attachments/assets/ab30366d-29ac-423f-bb8e-bafe8d181297" />


<img width="795" height="407" alt="image" src="https://github.com/user-attachments/assets/71418c5d-a94e-4737-b115-71ff55661bf2" />


<img width="795" height="407" alt="image" src="https://github.com/user-attachments/assets/36778a2f-17dd-4b8b-ba25-6e403d23dc4a" />

Docker deliverables
<img width="1092" height="901" alt="image" src="https://github.com/user-attachments/assets/a5f3cd53-be0f-4ed7-bd86-f3544df11a2b" />



1. What did you like about this exercise?

I enjoyed making the dockers again and config files, it feels like training a muscle.

2. What did you least like about this exercise?

Working with Cockpit, as I'm not used to it too much and I don't recall using it for any classes yet. However, it was a good exercise to learn for me.


**Commands I had used to help myself around this**

`virsh dumpxl victoria-server | grep -A8 "<disk`

Outputs the configuration files for the virtual machine.


<img width="963" height="467" alt="image" src="https://github.com/user-attachments/assets/a4dd3798-8c5f-4cb7-ba48-ef83ef9fa36f" />



`sudo virt-rescue -d victoria-server`

This command was used from the Libguestfs toolkit and acts like a rescue CD for virtual machine disks and storage devices. I did not use it too much as it runs on shell, and rather re-installed the virtual machine rather than messing with something I was not confident in. I did find this interesting though, and found something to search more of in my free time.

<img width="1427" height="635" alt="image" src="https://github.com/user-attachments/assets/648f0c81-f93a-4adf-94da-a76f3c42acb7" />

https://libguestfs.org/








