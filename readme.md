# Active Directory Enterprise Environment Simulation (Oracle VirtualBox)

![881ac7d9-746d-4b52-8b8c-0f8c4a8305bd](https://github.com/user-attachments/assets/9c3dea0f-2a48-4122-a54a-6b82a40f621c)

---

## Project Overview

In this project, I designed and deployed a fully functional **Active Directory enterprise lab** using **Oracle VirtualBox** to simulate a real-world corporate Windows domain environment. The objective was to recreate how Active Directory is commonly used in organizations to centrally manage users, computers, authentication, and network services.

The lab environment consisted of:

- A **Windows Server 2019** virtual machine acting as the **Domain Controller**
- A **Windows 10 Pro** virtual machine acting as a **domain-joined client workstation**
- A **custom PowerShell automation script** used to provision **1,000 domain user accounts**

This setup closely mirrors how enterprise IT teams deploy and manage Windows-based directory services at scale.

---

## Key Objectives

- Deploy and configure Active Directory Domain Services (AD DS)
- Implement DNS and DHCP for domain-based networking
- Automate large-scale user provisioning using PowerShell
- Join and authenticate a Windows 10 client to the domain
- Validate centralized identity and access management

---

## Technologies & Components Used

- Windows Server 2019
- Windows 10 Pro
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Network Address Translation (NAT)
- File and Storage Services
- Internet Information Services (IIS)
- PowerShell

---

## VirtualBox Environment Setup

Oracle VirtualBox was used to create and manage both virtual machines. The **Domain Controller** was deployed and fully configured first, followed by the **Windows 10 client**, which was added after Active Directory and user provisioning were complete.

**Domain Controller VM**
![1 DC VM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/05ee237c-3f07-4c7b-a2ac-61a7e2cc1a10)

**Client Workstation VM**
![2 CLIENT VM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/ee771bb1-0c2e-417d-8726-427fe1d26ec7)

---

## Windows Server 2019 & Active Directory Configuration

To properly separate internal and external traffic, the Domain Controller was configured with **two network adapters**:

- **Internet Adapter** – External connectivity via NAT
- **Internal Adapter** – Isolated domain traffic

The adapters were renamed for clarity to prevent administrative errors.

<img width="1779" height="826" alt="image" src="https://github.com/user-attachments/assets/6f37f617-5d03-4a32-90c1-520dd5f47a48" />

![Screenshot 2023-12-22 at 11 15 02 PM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/755917c5-e5b2-4293-88b4-ff2920a21b1a)

![Screenshot 2023-12-22 at 11 15 29 PM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/afd41583-cd29-4d9e-a721-f7bf9859f698)

---

## Server Roles & Services

The following Windows Server roles and services were installed and configured:

- Active Directory Domain Services
- DNS Server
- DHCP Server
- File and Storage Services
- Internet Information Services (IIS)

These roles represent a standard enterprise Windows infrastructure.

![Screenshot 2023-12-22 at 11 16 26 PM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/680e892c-bf21-4050-8f17-806c51ebd4cf)

---

## Automated User Provisioning (1,000 Users)

To simulate a realistic corporate directory, a **custom name list containing 1,000 fake employee names** was created.

<img width="1557" height="777" alt="image" src="https://github.com/user-attachments/assets/29d54745-a3f0-4971-9a2b-78bc24530194" />

A **custom PowerShell script** was executed to automate user creation. The script:

- Parsed first and last names from the text file
- Generated standardized usernames
- Assigned default passwords
- Created users directly in Active Directory

This approach reflects how organizations automate onboarding at scale.

<img width="1557" height="765" alt="image" src="https://github.com/user-attachments/assets/2a72496d-e4f5-47ba-ac87-ea3dc8451c9d" />

<img width="1557" height="763" alt="image" src="https://github.com/user-attachments/assets/4537cca2-ae24-4d8e-809a-6241d6e0cf25" />

<img width="1779" height="821" alt="image" src="https://github.com/user-attachments/assets/c6bd8225-7e41-445b-82ae-72d3f7ef4206" />

![Screenshot 2023-12-22 at 11 20 55 PM](https://github.com/EricMcclellan1/AD-Lab/assets/147299619/f522fb58-2229-4d71-a53d-233770b725c4)

---

## Joining the Windows 10 Client to the Domain

The Windows 10 Pro virtual machine was configured to use the **internal network**, ensuring all authentication and DNS traffic flowed through the Domain Controller.

Connectivity was validated by successfully pinging the domain (`mydomain.com`). The workstation was then joined to the domain.

To verify functionality, I logged into the Windows 10 client using **multiple domain user accounts** created earlier. Each login succeeded, confirming proper DNS resolution, authentication, and domain trust.

---

## Conclusion

This project provided hands-on experience designing, deploying, and managing a scalable Active Directory environment. Through this lab, I strengthened my understanding of:

- Enterprise identity and access management
- Active Directory architecture and administration
- PowerShell automation for user lifecycle management
- Windows Server networking and role configuration
- Real-world corporate IT infrastructure design

This lab closely reflects how Active Directory is implemented in production environments and serves as a strong portfolio project for system administration, IT operations, and cybersecurity roles.
