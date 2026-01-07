Azure Linux Virtual Machine Provisioning with Terraform
Project Overview
This project demonstrates the use of Infrastructure as Code (IaC) to automate the deployment of a cloud-native environment in Microsoft Azure. It utilizes Terraform to provision a complete virtual infrastructure stack, including networking components and a Linux compute instance, ensuring a repeatable and consistent deployment process.

Architecture Components
The Terraform configuration automates the creation of the following resources:

1. Resource Governance
Resource Group: Acts as a logical container for all assets, deployed in the East US region.

2. Networking Infrastructure
Virtual Network (VNet): A private network space with a 10.0.0.0/16 address space.

Subnet: A dedicated segment within the VNet (10.0.1.0/24) to host the virtual machine.

Network Interface (NIC): Enables the Virtual Machine to communicate with the virtual network using dynamic private IP allocation.

3. Compute Instance
Linux Virtual Machine: A Standard_B1s instance running Ubuntu Server 18.04-LTS.

Storage: Configured with a Standard_LRS OS disk for cost-effective, reliable storage.

Security: Provisioned with administrative credentials (note: password authentication is used for lab purposes; SSH keys are recommended for production environments).

Technical Stack
Cloud Provider: Microsoft Azure

IaC Tool: Terraform (HCL)

Provider: azurerm

Operating System: Ubuntu Server 18.04-LTS

Deployment Instructions
Prerequisites
Azure CLI installed and authenticated via az login.

Terraform installed on your local machine.

An active Azure Subscription.

Execution Steps
Initialize: Download necessary providers and initialize the working directory.

Bash

terraform init
Plan: Preview the execution plan to verify the 5 resources to be created.

Bash

terraform plan
Apply: Deploy the infrastructure to Azure.

Bash

terraform apply
Destroy: Cleanup resources once they are no longer needed.

Bash

terraform destroy
Skills Demonstrated
Cloud Architecture: Designing and linking VNets, Subnets, and NICs.

Automation: Eliminating manual portal configuration through HCL scripting.

Dependency Management: Utilizing Terraform's implicit dependencies to ensure resources (like the NIC) are created only after the Subnet is available.

Infrastructure Security: Implementing basic identity and access management for virtual instances.
