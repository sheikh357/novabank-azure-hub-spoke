# Deployment and configuration

This describes the actual Azure Portal deployment. The resource group was named `rg-younas-novabank-network`. The resource names below are lab identifiers, and the addresses are private RFC 1918 addresses.

## 1. Address planning

| VNet | Subnet | CIDR |
|---|---|---|
| vnet-hub | AzureFirewallSubnet | 10.0.1.0/26 |
| vnet-hub | AzureFirewallManagementSubnet | 10.0.2.0/26 |
| vnet-hub | AzureBastionSubnet | 10.0.3.0/26 |
| vnet-spoke-core | snet-core | 10.1.1.0/24 |
| vnet-spoke-cards | snet-cards | 10.2.1.0/24 |

## 2. Global VNet peering

The four links were `hub-to-core`, `core-to-hub`, `hub-to-cards` and `cards-to-hub`. Both hub-spoke pairs were connected and fully synchronized, with forwarded traffic permitted. No direct spoke peering was created.

## 3. Centralized security and diagnostics

- Firewall: `afw-hub` (Basic), private next hop 10.0.1.4.
- Firewall policy: `afwp-novabank` (Basic).
- Bastion: `bas-hub` (Basic), AzureBastionSubnet.
- Log Analytics: `law-novabank`.
- Diagnostic setting: `diag-afw-novabank`, resource-specific structured logs.

The firewall uses a dedicated management subnet, as required by its Basic deployment configuration.

## 4. Private workloads

| Resource | Core | Cards |
|---|---|---|
| VM | vm-core01 | vm-cards01 |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |
| Size | Standard F2als v6 | Standard D2s v5 |
| Private IPv4 | 10.1.1.4 | 10.2.1.4 |
| NIC NSG | nsg-core | nsg-cards |
| Public IP | None | None |

The workload NIC NSGs permit SSH from 10.0.3.0/26 at priority 100 and deny other inbound SSH at priority 110. The Cards NSG also permits TCP 443 from 10.1.0.0/16 at priority 120.

## 5. Regional user-defined routes

Each route table is in the same region as its associated workload subnet. All four configured routes use next-hop type Virtual appliance with IP 10.0.1.4.

| Table | Subnet | Prefix |
|---|---|---|
| rt-core-to-fw | snet-core | 0.0.0.0/0 |
| rt-core-to-fw | snet-core | 10.2.0.0/16 |
| rt-cards-to-fw | snet-cards | 0.0.0.0/0 |
| rt-cards-to-fw | snet-cards | 10.1.0.0/16 |

The more-specific hub peering route preserves Bastion access. The reciprocal spoke routes send inter-spoke traffic and its return path through the same stateful firewall.

## 6. Firewall rules

| Collection (priority) | Rule | Scope | Action |
|---|---|---|---|
| rc-spoke-to-spoke (200) | allow-core-to-cards-https | 10.1.0.0/16 → 10.2.0.0/16, TCP 443 | Allow |
| rc-internet (300) | allow-partner | Both spoke CIDRs → api.github.com and www.microsoft.com, HTTP 80/HTTPS 443 | Allow |
| rc-internet (300) | allow-updates | Both spoke CIDRs → WindowsUpdate FQDN tag, HTTPS 443 | Allow |
| Implicit default | Unmatched traffic | All other traffic traversing firewall | Deny |

The WindowsUpdate tag does not provide an Ubuntu patching solution. A production Ubuntu workload needs separately approved update destinations.

## 7. Portal workflow

1. Create the resource group, VNets and subnets; confirm regions and non-overlapping ranges.
2. Connect each spoke to the hub with bidirectional global peering; enable the required forwarded traffic settings.
3. Deploy the Basic firewall and policy in West US and configure diagnostic logs to Log Analytics.
4. Deploy private Ubuntu VMs in their respective regions with SSH-key authentication, no public IPs, and the NIC NSGs. Establish Bastion connectivity.
5. Create and associate separate regional route tables. Verify effective routes at the VM NICs.
6. Deploy the network and application policy rules.
7. Validate permitted and denied communication and inspect structured KQL results.
8. Capture the resource inventory, workbook charts and architecture documentation.

## 8. Operational considerations

This is an academic lab rather than a production-ready financial environment. It does not demonstrate regulatory compliance, TLS inspection, IDPS, multi-hub failover or comprehensive workload hardening. After preserving the evidence and completing the demonstration, review Azure costs and delete only lab resources that are no longer required. The author confirmed deletion of `rg-younas-novabank-network` on 29 December 2026 after the deployment was tested and evidence preserved. The original architecture and configurations are retained here for reference; the deployment is no longer live. The deletion was author-reported, not independently verified through the Azure subscription, and this record does not assert a zero remaining subscription balance or absence of resources outside the group.
