# What is infrastructure as Code? (Iac)

IaC is the practice of managing infrastructure through machine-readable configuration files rather than manual files. Instead of running `virt-install` with a dozen flags, you write a configuration file that describes the VM you want. A tool reads that file and creates (or modifies) the infrastructure to match.

[To read more](https://research.cyfidant.com/sys350/module2-lecture.html#ref-2))


## **The core idea**

Your infrastructure becomes a text file that you can read, edit, version and share. The tool ensures reality matches the file. If someone changes something *manually* , the tool can detect the drift and correct it.


Lab Start


# Cleanup: Remove Module 1 Configuratrion

Run all of these commands in order. Stop running containers, and VMs before destroying their definition. This ensures that data is not in use when you remove disk images and storage pools.


## Docker Cleanup

Remove all Docker containers, networks, volumes and images created during Module 1. This returns the Docker to a clean state so you can recreate everything with Terraform.

First, add self to docker group. This is so you don't need to keep adding sudo.

`sudo usermod -aG docker $USER`

<img width="642" height="50" alt="image" src="https://github.com/user-attachments/assets/782fc3c6-befa-44e7-aff6-277fa0314926" />

Confirm with id command

<img width="965" height="140" alt="image" src="https://github.com/user-attachments/assets/586a9389-2a3e-4e16-8626-e1ee666936d3" />




#Stop all running container

docker stop $(dockerps -q)

#Remove all container

docker rm $(docker ps -aq)

Nuclear option (removes everything)

`docker system prune -a --volumes -f`

And continue to check if it is all cleaned up

<img width="790" height="400" alt="image" src="https://github.com/user-attachments/assets/59caba2e-219d-46fc-b678-5426193a0a36" />


<img width="1073" height="861" alt="image" src="https://github.com/user-attachments/assets/e4d70788-5c42-4dc0-92da-a7fb8df503c2" />

Now the docker is all cleaned up, you are ready to move on.


## Shares Server Setup

## Student name variable

Every terrforam config must include a `student_name` variable. It prefixes all recourse names an seperate sport allocations between students.

* Create a working directory for the Terraform config

`mkkdir -p ~/terraform-module2`

`cd ~/terraform-module2`


# Terraform & libvirt

Continue to make a file inside the directory called variables.tf

`nano variables.tf`

<img width="773" height="324" alt="image" src="https://github.com/user-attachments/assets/9efa4ba4-8460-498c-b10c-c456af885225" />


Continue to set your actual value in a separate file called terraform.tfvars 

`nano terraform.tfvars`

<img width="853" height="246" alt="image" src="https://github.com/user-attachments/assets/3d85ef95-0d30-4fa5-b91d-1a5c5c23bdc5" />

Then continue to run the Terraform commands

```
terraform init
terraform plan
```

<img width="951" height="326" alt="image" src="https://github.com/user-attachments/assets/17a9262b-b8f4-4bc6-80e3-637c16fec15e" />


# My Configurations

My variables.tf file

<img width="1262" height="616" alt="image" src="https://github.com/user-attachments/assets/b2fe40a5-f735-41ff-aff1-f4013fe0f039" />



My terraform.tfvars file

<img width="1269" height="532" alt="image" src="https://github.com/user-attachments/assets/b379ad0d-dd9d-4705-954a-5aa6f4f83bca" />

My main.tf file

<img width="1048" height="900" alt="image" src="https://github.com/user-attachments/assets/aaf9603a-e7bc-4a92-93ee-0948bd14a495" />



My main-libvirt.tf

<img width="1258" height="1000" alt="image" src="https://github.com/user-attachments/assets/0d04c55a-04e4-464d-a024-9b4e0924fb18" />

<img width="863" height="997" alt="image" src="https://github.com/user-attachments/assets/2f29a704-c3f5-4c27-8083-2885dc39eb6a" />


<img width="602" height="390" alt="image" src="https://github.com/user-attachments/assets/a5bd5b44-aae8-4940-a551-880dbc08f627" />


Exaplanations

`libvirt_network` replaces the old virsh net-define and virsh net-start workflow. It defined a NAT worked with a DHCP range, so VMs get IPs automativally.


`libvirt_pool` replaces `virsh pool-define-as`. This is the storage pool where disk images live which is `/var/lib/libvirt/images` , which explicitly ownership permissions so QEMU can actually read it.


`libvirt_vbolume` (Which there are 2 of)
 
- One is for the Ubuntu cloud image, which is downloaded from the Ubtuntu cloud-images URL.

- One for the actual VM disk, which uses `backing_stor`e to reference the base image.

- `libvirt_domain` This is the VM itself, which defines the memory, vCPUS, disk, network interface and VNC graphics.




Once all is set, run `terraform.apply`

If all is good, this should be the output- without any red errors.

<img width="1235" height="364" alt="image" src="https://github.com/user-attachments/assets/2c3cc517-7eb8-43f6-b28b-14bf8bd179a3" />



Continue to verify if everything works

<img width="1551" height="250" alt="image" src="https://github.com/user-attachments/assets/cd438642-b7dc-4a53-bac3-c18cc7f132b5" />



# Git push

<img width="818" height="281" alt="image" src="https://github.com/user-attachments/assets/c379c92f-eba9-444a-a92e-c061a8c3f000" />


Sucesfully pushed into this REPO







# My troubleshooting issues within this lab


* Duplicate provider block error

- I initially had a seperate terrform required_provers block in `main.tf` AND `main-libvirt.tf` I found out then Terraform merges _all_ .tf files in a directory into one module, so having two providers blocks gave me an error. I fixed it by combining both providers for docker and libvirt into one block, in `main.tf` , and removed it from the `main-libvirt.tf`


- Authentication with GIT I had the most trouble with. I had forgotten that Github takes token for pushes instead of passwords, so I ended up making a token.

With that being said, it still gave me trouble with tokens, and got a 403 error. A 403 Github error means that Github recognizes who you are, but the local machine is presenting credentials that do not have write access to that specific repos. i went into token settings, chose the correct repository, and add "Contents: Read and write" permissions, before it would authorized a push. Once that was set, I had no issues.

