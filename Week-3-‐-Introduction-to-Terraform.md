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

EVery terrforam config must include a `student_name` variable. It prefixes all recourse names an seperate sport allocations between students.

* Create a working directory for the Terraform config

`mkkdir -p ~/terraform-module2`

`cd ~/terraform-module2`

Continue to make a file inside the directory called variables.tf

`nano variables.tf`

<img width="773" height="324" alt="image" src="https://github.com/user-attachments/assets/9efa4ba4-8460-498c-b10c-c456af885225" />


Continue to set your actual value in aseperate file called terraform.tfvars 

`nano terraform.tfvars`

<img width="853" height="246" alt="image" src="https://github.com/user-attachments/assets/3d85ef95-0d30-4fa5-b91d-1a5c5c23bdc5" />

Then continue to run the Terraform commands

```
terraform init
terraform plan
```

<img width="951" height="326" alt="image" src="https://github.com/user-attachments/assets/17a9262b-b8f4-4bc6-80e3-637c16fec15e" />


My Configurations


