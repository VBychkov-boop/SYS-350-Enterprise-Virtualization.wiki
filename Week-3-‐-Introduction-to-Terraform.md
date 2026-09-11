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



```
#Stop all running container

docker stop $(dockerps -q)

#Remove all container

docker rm $(docker ps -aq)
```