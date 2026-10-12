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


