# NovaBank — Multi-region Azure Hub-and-Spoke Secure Network

A hands-on Azure networking and security lab for a fictional digital bank. Built and tested through the Azure Portal as part of the Pakistan Software Export Board (PSEB) Cloud Infrastructure training programme at PNY Trainings.

**Author:** Muhammad Younas Sohail  
**Completed:** December 2026  
**Scope:** Educational infrastructure deployment and validation, not a production banking system.  
**Deployment status:** Completed, tested and documented. The lab resource group was deleted after evidence capture (author-confirmed, 29 December 2026). No live deployment is provided by this repository.

[LinkedIn project showcase](https://www.linkedin.com/feed/update/urn:li:activity:7543673083476283393/)

## Architecture

![NovaBank multi-region Azure architecture](architecture/novabank-architecture.png)

[View vector diagram (SVG)](architecture/novabank-architecture.svg) · [Download diagram (PDF)](architecture/novabank-architecture.pdf)

A centralized West US hub provides firewall inspection, secure administration and logging for private Linux workloads in Germany West Central and Japan East. There is no direct spoke-to-spoke peering. Azure VNet peering is non-transitive; separate regional user-defined routes and the hub firewall provide controlled transit.

| Region | Network | CIDR | Workload |
|---|---|---|---|
| West US | `vnet-hub` | `10.0.0.0/16` | Azure Firewall Basic, Bastion Basic, Log Analytics |
| Germany West Central | `vnet-spoke-core` | `10.1.0.0/16` | `vm-core01` — `10.1.1.4` |
| Japan East | `vnet-spoke-cards` | `10.2.0.0/16` | `vm-cards01` — `10.2.1.4` |

## What I implemented

- Planned non-overlapping address spaces in three Azure regions.
- Connected both spokes to the hub using global VNet peering.
- Deployed Azure Firewall Basic and a centralized firewall policy.
- Configured a single Azure Bastion for SSH into private Ubuntu VMs with no public IPs.
- Configured NIC network security groups and two region-specific route tables, forwarding internet-bound and cross-spoke traffic to the firewall.
- Used application rules for approved FQDNs and network rules for permitted Core-to-Cards HTTPS.
- Enabled structured firewall diagnostics in Log Analytics and analyzed traffic using KQL and Azure Monitor workbooks.

## Verified security results

| Test | Observed result |
|---|---|
| Bastion SSH to both private VMs | Connected |
| Core → Cards, TCP 443 | HTTP 200 from temporary TLS test server |
| Core → Cards, TCP 22 | Denied |
| Core → GitHub API | HTTP 200 |
| Core → Microsoft website | HTTP 200 (HTTP/1.1 retry) |
| Core → Google HTTPS | Denied |
| Both workload VMs | No public IP addresses |
| Central firewall logs | Allowed and denied decisions recorded |

### Firewall audit results

Captured 24-hour workbook on 29 December 2026:

| Structured log table | Allow | Deny | Total |
|---|---:|---:|---:|
| AZFWApplicationRule | 5 | 235 | 240 |
| AZFWNetworkRule | 3 | 7 | 10 |
| **Total** | **8** | **242** | **250** |

These are log records, not unique connections or attacks. Many denied application records were background Ubuntu service requests.

![Firewall workbook showing 250 structured events](evidence/08-firewall-workbook.png)

![Firewall audit: allowed 443 and denied 22](evidence/07-network-rule-results.png)

## Repository guide

- [Implementation and configuration](docs/implementation.md) — addressing, routes, policy, and portal workflow.
- [Security validation and evidence](docs/validation.md) — test results, screenshot references and limitations.
- [KQL audit queries](docs/firewall-audit.kql) — reusable query examples for Azure Monitor.
- [Architecture files](architecture/) — PNG, SVG and PDF.
- [Cropped deployment evidence](evidence/) — selected screenshots without the Azure portal account headers.

## Key lessons

The most important architecture lesson was that peering alone does not make spoke networks transitive. Regional UDRs and a stateful firewall enabled intentional transit without adding direct spoke-to-spoke peering. Effective routes and allow/deny logs helped verify both routing behavior and policy enforcement.

This deployment was a lab: certificate validation, independently initiated reverse HTTPS, and approved internet access from the Cards VM were not independently tested. Ubuntu update endpoints were blocked by the demonstrated allowlist and would require an approved patching policy in production. A single cross-region hub also introduces latency and a shared dependency.

## Cleanup and next steps

The original deployment has been decommissioned to avoid ongoing lab resource charges. The diagrams, configuration and results describe the historical deployment; reader-run KQL queries require a new or retained workspace with relevant logs. The original test results have not been rerun after deletion.

Future improvements include a Bicep or Terraform deployment, an approved Ubuntu patching allowlist, trusted TLS certificate validation, and measured cross-region latency and resilience. These are proposed enhancements, not features delivered in this lab.

## Acknowledgments

This project was completed during the [Pakistan Software Export Board (PSEB)](https://www.linkedin.com/company/pseb/) Cloud Infrastructure training programme at [PNY Trainings](https://www.linkedin.com/company/pny-trainings/), with guidance from [Muhammad Arslan Akmal](https://www.linkedin.com/in/arslanakmal/).

The repository contains documentation and evidence, not an automated infrastructure-as-code deployment. Raw screenshots, account identifiers, private submission details and credentials are intentionally excluded.
