# Cloud Deployment Models

## What Are Cloud Deployment Models?

A **cloud deployment model** describes how cloud resources are deployed, where they run, and how they are managed.

The main deployment models are:

- Private cloud
- Public cloud
- Hybrid cloud
- Multicloud

## 1. Private Cloud

A **private cloud** is a cloud environment dedicated to a single organization.

- It can be hosted in the organization's own on-premises data center.
- It can also be hosted and managed by a third-party provider.
- The organization has greater control over its resources and security.
- Its resources are not shared with other organizations.
- It can have higher costs and may provide fewer of the cost and scalability benefits associated with public cloud.

**Managed by:** The organization or a third party.

## 2. Public Cloud

A **public cloud** is built, operated, and maintained by a cloud service provider.

- Cloud services are made available to customers over the internet.
- The provider manages the underlying physical infrastructure.
- Resources can be provisioned and removed quickly.
- Customers generally pay for the resources they use.
- It can scale without the customer purchasing and maintaining its own data-center hardware.

**Managed by:** The cloud provider.

**Important:** Public cloud means the services are available to customers; it does not mean that every customer's data is publicly accessible.

## 3. Hybrid Cloud

A **hybrid cloud** combines a private cloud environment with a public cloud environment, connected so that they can work together.

- It provides flexibility.
- An organization can choose where to run its applications and workloads.
- Sensitive or regulated workloads can remain in a private environment.
- The organization can use public cloud resources when it needs additional capacity, such as during temporary increases in demand.

**Managed by:** The organization and the cloud provider, depending on the environment and services.

## 4. Multicloud

**Multicloud** means using cloud services from two or more cloud providers.

- An organization can use different features and services from different providers.
- It can choose the provider that best fits a particular workload or requirement.
- It must manage resources and security across multiple cloud environments.

**Example:** Using Microsoft Azure for one workload and another cloud provider for a different workload.

## Hybrid Cloud vs. Multicloud

| Hybrid cloud | Multicloud |
|---|---|
| Combines private and public cloud environments. | Uses services from two or more cloud providers. |
| Focuses on connecting different deployment environments. | Focuses on using multiple cloud providers. |

An organization can use both approaches at the same time.

## Azure Arc

**Azure Arc** is a set of technologies that helps organizations manage resources across different environments, including on-premises infrastructure, other clouds, and Azure.

It helps provide consistent management across environments, regardless of the cloud deployment model being used.

## Easy-to-Remember Examples

These are simple memory aids, not strict rules:

- **Startup = Public cloud:** Often useful when a company wants to get started quickly without building its own data center.
- **Bank = Private cloud:** A private environment may be chosen when an organization needs greater control over its infrastructure.
- **International company = Multicloud:** A large organization may use services from multiple cloud providers for different needs.

## Key Takeaways

- **Private cloud:** Dedicated to one organization.
- **Public cloud:** Cloud provider operates the infrastructure and offers services to customers.
- **Hybrid cloud:** Private and public cloud environments work together.
- **Multicloud:** Uses two or more cloud providers.
- **Azure Arc:** Helps manage resources across different environments.
