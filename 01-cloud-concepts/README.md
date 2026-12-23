# 01 — Cloud concepts

**Exam weight: 25–30%**

## Checklist

- [ ] Define cloud computing and consumption-based pricing.
- [ ] Explain the shared responsibility model.
- [ ] Compare public, private and hybrid cloud.
- [ ] Explain high availability, scalability, elasticity, reliability and predictability.
- [ ] Describe security, governance and manageability benefits.
- [ ] Compare IaaS, PaaS and SaaS.
- [ ] Explain serverless computing.

## Cloud models

| Model | Description | Example |
|---|---|---|
| Public | Provider-operated infrastructure shared by customers with logical isolation | Hosting an application in Azure |
| Private | Cloud infrastructure dedicated to one organization | Workloads requiring dedicated infrastructure |
| Hybrid | Integrates on-premises/private infrastructure with public cloud | Extending a datacenter into Azure |

## Shared responsibility

The provider is responsible for the cloud infrastructure. The customer remains responsible for some or all workloads, data, identities and configurations. The split depends on the service model: customers generally manage more in IaaS and less in SaaS.

## Cloud benefits

- **High availability:** services are designed to remain accessible.
- **Scalability:** resources can be increased or decreased to meet demand.
- **Elasticity:** capacity can adjust as demand changes.
- **Reliability:** systems can recover and continue through failures.
- **Predictability:** performance and cost can be monitored and forecast.
- **Manageability:** resources can be managed through portals, APIs and automation.

## Service types

| Type | Provider manages | Customer typically manages |
|---|---|---|
| IaaS | Datacenter, networking, hosts and virtualization | OS, configuration, applications and data |
| PaaS | Infrastructure, OS and managed platform | Application code, configuration and data |
| SaaS | Application and underlying platform | Usage, data governance and access configuration |

Examples: Azure Virtual Machines are IaaS; Azure App Service is PaaS; Microsoft 365 is SaaS.

## Serverless

The provider manages server infrastructure and capacity; developers focus on code or workflows. Serverless does not mean servers do not exist. Azure Functions is a common example.

## DevOps perspective

Choose a service model based on the control and operational effort required. Prefer managed services when they reduce undifferentiated work. Design for elasticity and availability, and understand which security tasks remain the team's responsibility.

## Quick review

1. On-premises plus public cloud? **Hybrid cloud.**
2. Which model offers the most infrastructure control? **IaaS.**
3. Does serverless mean there are no servers? **No.**

## References

- [Official AZ-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [What is cloud computing?](https://learn.microsoft.com/en-us/training/modules/describe-cloud-computing/)
