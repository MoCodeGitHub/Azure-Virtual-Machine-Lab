# Azure Secure Linux VM Deployment Lab

<img width="1907" height="910" alt="Image" src="https://github.com/user-attachments/assets/321fd9af-1d06-46bd-a90c-c47139a022fb" />

## Overview

This project demonstrates the deployment and basic security configuration of a Linux virtual machine in Microsoft Azure. The lab focuses on secure remote access, network segmentation, and access control using Azure-native networking and security components.

A virtual machine running Ubuntu 24.04 LTS was deployed inside a custom Virtual Network (VNet) and protected using a Network Security Group (NSG). SSH access was configured using key-based authentication and restricted to a trusted public IP address to reduce exposure to unauthorized access attempts.

This project simulates a real-world foundational cloud deployment scenario used in infrastructure and security environments.

---

## Objectives

- Deploy a Linux virtual machine in Microsoft Azure
- Create and configure a Virtual Network (VNet)
- Implement subnet-based network segmentation
- Configure a Network Security Group (NSG)
- Enable SSH key-based authentication
- Restrict inbound SSH access to a trusted IP address
- Apply basic cloud security best practices

---

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network (VNet)
- Azure Network Security Group (NSG)
- Ubuntu Server 24.04 LTS
- SSH (Secure Shell)
- Public IP configuration

---

## Architecture

The virtual machine was deployed inside a segmented Azure Virtual Network and secured using NSG rules.


<img width="1908" height="891" alt="Image" src="https://github.com/user-attachments/assets/ae23179f-7751-4304-b909-8db2a94bd492" />


<img width="1909" height="902" alt="Image" src="https://github.com/user-attachments/assets/d3e03005-2fc0-4055-99d2-7baf53a5911c" />


<img width="1909" height="912" alt="Image" src="https://github.com/user-attachments/assets/ce6d8d97-4ef0-47e7-ae81-1765f61ec25b" />


<img width="1910" height="911" alt="Image" src="https://github.com/user-attachments/assets/38c6e8ee-109c-4a7c-a906-3913ac69a7e9" />


<img width="1907" height="908" alt="Image" src="https://github.com/user-attachments/assets/f18816d4-1269-4b96-8d75-0c6c96aface9" />


<img width="1909" height="912" alt="Image" src="https://github.com/user-attachments/assets/a17cf89a-abc5-4f56-aa40-4bf45779f14a" />


<img width="1911" height="918" alt="Image" src="https://github.com/user-attachments/assets/403ec2e0-cf46-462a-82a6-3d44492ddd23" />


<img width="1911" height="914" alt="Image" src="https://github.com/user-attachments/assets/99c7fb70-3238-49b4-94f9-0d89b9ca6aa2" />


<img width="1905" height="916" alt="Image" src="https://github.com/user-attachments/assets/dce63eda-90d6-4035-b3f7-83335a412999" />


<img width="1907" height="840" alt="Image" src="https://github.com/user-attachments/assets/d8c6c987-17f6-40a9-9830-6967d6ac80b2" />


<img width="1904" height="911" alt="Image" src="https://github.com/user-attachments/assets/4a40955c-c990-42c9-89de-4b456043fb6c" />


<img width="1907" height="914" alt="Image" src="https://github.com/user-attachments/assets/ca302363-5bc9-4098-81d0-703f54eeec59" />


<img width="1913" height="910" alt="Image" src="https://github.com/user-attachments/assets/e95c1c02-299c-4ccc-ac42-490ecafd886f" />


<img width="1905" height="906" alt="Image" src="https://github.com/user-attachments/assets/bde0d289-bedb-4244-a7e6-da24e38d3dd7" />


<img width="1909" height="907" alt="Image" src="https://github.com/user-attachments/assets/4ff25782-3a5c-4f15-bf15-89c1af2c3f93" />


---

## Deployment Steps

### 1. Create Resource Group

A new resource group was created to logically group all resources:

- Resource Group Name: **RG-VM-Lab**
- Region: **West Europe**

---

### 2. Create Virtual Network

A Virtual Network (VNet) was deployed to host the VM.

Configuration:

- VNet Name: **VNet-Lab**
- Address Space: **10.0.0.0/16**
- Subnet Name: **default**
- Subnet Range: **10.0.0.0/24**

---

### 3. Create Virtual Machine

A Linux VM was deployed using Ubuntu 24.04 LTS.

Configuration:

- VM Name: **VM-Lab-01**
- Operating System: **Ubuntu 24.04 LTS**
- Size: **Standard B2ts_v2**
- Authentication Type: **SSH Key**
- Username: **redacted**
- Region: **West Europe (Zone 2)**

---

### 4. Configure Network Security Group (NSG)

An NSG was automatically created and attached to the VM network interface.

Inbound Rule:

- Name: **SSH**
- Port: **redacted**
- Protocol: **TCP**
- Source: **Trusted Public IP**
- Action: **Allow**

All other inbound traffic remained blocked by default.

---

### 5. Restrict SSH Access

SSH access was restricted to a specific public IP address instead of allowing connections from all sources.

This reduces exposure to:

- Brute-force attacks
- Unauthorized scanning
- Remote exploitation attempts

---

## Security Considerations

The following security controls were implemented:

- SSH key-based authentication (password login disabled)
- Network Security Group inbound filtering
- Restricted SSH access to trusted IP address
- Default deny inbound traffic rule
- Minimal exposed ports (SSH only)

These practices align with common cloud security baseline recommendations.

---

## Validation

Deployment was verified by:

- Confirming VM provisioning success
- Verifying NSG inbound rules
- Confirming public IP assignment
- Reviewing network configuration
- Ensuring SSH access was restricted

---

## Screenshots

The following screenshots document the deployment process:

- Resource Group Creation
- Virtual Network Configuration
- VM Deployment Settings
- NSG Inbound Rules
- SSH Restriction Configuration
- Final VM Overview

(Screenshots stored in `/screenshots` directory)

---

## Lessons Learned

Through this project, the following skills were reinforced:

- Azure resource deployment workflow
- Virtual networking fundamentals
- Secure remote access configuration
- Network security rule implementation
- Basic cloud infrastructure hardening

---

## Future Improvements

Potential enhancements for this environment:

- Implement Azure Bastion access
- Configure Azure Firewall
- Enable VM monitoring and alerts
- Deploy additional subnets
- Add private networking components
- Implement backup and recovery

---


