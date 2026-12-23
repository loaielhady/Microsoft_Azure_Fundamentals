# Shared Responsibility Model

## What Is the Shared Responsibility Model?

The **Shared Responsibility Model** explains how security and management responsibilities are divided between a cloud provider and the customer (consumer).

The exact responsibilities depend on the cloud service model and the services being used.

## Cloud Provider Responsibilities

The cloud provider is responsible for the underlying physical infrastructure, including:

1. Physical security of the data center
2. Power
3. Cooling
4. Physical network connectivity
5. Physical data center facilities
6. Physical networking equipment
7. Physical hosts and hardware

## Customer Responsibilities

The customer is always responsible for important areas such as:

1. The data and information stored in the cloud
2. The devices used to connect to cloud services
3. The accounts and identities of people, services, and devices in their environment
4. Managing access to their resources and data

## Responsibilities That Depend on the Service

Some responsibilities change depending on the cloud service model and how the service is deployed. These can include:

- Operating system (OS)
- Network controls
- Applications
- Identity and access configuration

For example, with a virtual machine (VM), the customer is generally responsible for managing the guest operating system and the software installed on it. With a managed platform or software service, the provider takes on more of the underlying management.

## Example: SQL Database Installed on a Virtual Machine

Suppose you deploy a virtual machine from a cloud provider and install SQL database software on it.

In this case:

- The cloud provider manages the physical data center, physical network, and physical host.
- You manage the virtual machine's operating system.
- You are responsible for updating, patching, and maintaining the SQL database software you installed.
- You are responsible for the data and information stored in that database, including protecting access to it.

The fact that the VM runs in the cloud does not mean the provider manages all the software you install inside it.

## How Responsibility Changes Across Service Models

| Service model | Customer is mainly responsible for | Cloud provider is mainly responsible for |
|---|---|---|
| On-premises | Managing the complete environment, including physical infrastructure and software. | No cloud provider is hosting the environment. |
| IaaS | Operating system, applications, data, and relevant configurations. | Physical infrastructure and virtualization layer. |
| PaaS | Applications and data. | Infrastructure, operating system, and managed platform. |
| SaaS | Data, user access, and how the service is used. | The application and the underlying platform and infrastructure. |

The exact division can vary by service. Always check the responsibilities for the specific cloud service.

## Easy-to-Remember Summary

- **On-premises = You manage everything.**
- **IaaS = You manage the software; the provider manages the infrastructure.**
- **PaaS = You manage the application and data; the provider manages the platform.**
- **SaaS = The provider manages the application; you manage your data, access, and how you use the service.**

## Key Takeaways

- Responsibility is shared between the cloud provider and the customer.
- The provider is responsible for the physical cloud infrastructure.
- The customer remains responsible for their data, devices, and identities.
- Responsibilities such as the OS, network controls, and applications depend on the service model.
- The more managed the cloud service is, the more management responsibility the provider takes on.
