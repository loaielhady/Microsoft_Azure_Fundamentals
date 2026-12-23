# Cloud Concepts

Cloud concepts are the fundamental ideas behind cloud computing. They explain how computing services are delivered over the internet, how cloud environments are organized, who is responsible for managing and securing them, and why organizations use them.

## 1. Cloud Computing

Cloud computing is the delivery of computing services over the internet. These services can include:

- Compute and virtual machines
- Storage
- Databases
- Networking
- Analytics and artificial intelligence (AI)
- Internet of Things (IoT) services

Instead of buying and maintaining all the required physical infrastructure, an organization can use services provided by a cloud provider.

## 2. Cloud Deployment Models

Deployment models describe where cloud resources run and who can use the environment.

| Model | Description |
|---|---|
| Public cloud | Cloud services are provided over the internet by a third-party provider. Customers share the provider's underlying infrastructure, while their data and resources remain logically separated. |
| Private cloud | A cloud environment dedicated to a single organization. It can be hosted in the organization's own data center or by a third party. |
| Hybrid cloud | Combines private infrastructure with public cloud services, allowing an organization to choose where workloads run. |
| Multicloud | Uses cloud services from more than one cloud provider. |

**Remember:**
- Startup using cloud services: often public cloud.
- Organization with dedicated cloud requirements: may use private cloud.
- Organization combining its own environment with a public provider: hybrid cloud.
- Organization using services from multiple providers: multicloud.

These are examples, not fixed rules for choosing a model.

### Azure Arc

Azure Arc is a set of technologies that helps manage resources across different environments, including on-premises, multicloud, and Azure. It extends Azure management capabilities beyond Azure itself.

## 3. Cloud Service Models

Service models describe how much of the technology stack the cloud provider manages.

| Model | Provider manages | Customer manages |
|---|---|---|
| IaaS (Infrastructure as a Service) | Physical infrastructure and virtualization | Operating system, applications, data, and relevant configurations |
| PaaS (Platform as a Service) | Infrastructure, operating system, and platform/runtime | Applications and data |
| SaaS (Software as a Service) | The application and underlying platform/infrastructure | Data, user access, and how the service is used |

**Easy way to remember:**
- IaaS: You manage the software; the provider manages the infrastructure.
- PaaS: You manage your application and data; the provider manages the platform.
- SaaS: The provider manages the application; you still manage your data and access.

## 4. Shared Responsibility Model

The Shared Responsibility Model explains how security and management responsibilities are divided between the cloud provider and the customer.

The provider is always responsible for the physical cloud infrastructure, such as:
- Physical data centers and physical security
- Physical networking
- Power and cooling
- Physical hosts

The customer is always responsible for:
- The data and information stored in the cloud
- The accounts, identities, and access they configure
- The devices they use to access cloud services

Other responsibilities depend on the service model. For example, with an IaaS virtual machine, the customer is generally responsible for managing the guest operating system, including updates and patches, and for maintaining applications such as a database installed on that VM.

## 5. Benefits of Cloud Computing

- **Scalability:** Increase or decrease resources to meet demand.
- **Elasticity:** Automatically or quickly adjust resources as demand changes.
- **High availability:** Design services to remain accessible when failures occur.
- **Reliability:** Build solutions that recover and continue operating.
- **Predictability:** Estimate performance and costs using monitoring and planning.
- **Security:** Use provider security capabilities and apply customer security controls.
- **Governance:** Apply policies and standards to manage resources.
- **Manageability:** Manage cloud resources through portals, command-line tools, APIs, and automation.

## Key Takeaways

- Cloud computing delivers computing services over the internet.
- Deployment models describe where resources run and how the environment is organized.
- Service models describe what the provider manages and what the customer manages.
- The customer remains responsible for their data and access, even when using SaaS.
- Azure Arc helps manage resources across Azure, on-premises, and multicloud environments.
- Cloud benefits include scalability, elasticity, availability, reliability, and manageability.

## Related Notes

- [Cloud Computing](./Cloud-Computing.md)
- [Cloud Models](./Cloud-Models.md)
- [Shared Responsibility Model](./Shared-Responsibility.md)
