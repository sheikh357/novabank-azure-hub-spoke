# Validation and selected evidence

The screenshots are cropped from the actual deployment and tests, not mockups. Only the private lab IP addresses and relevant resource names are retained; account headers and portal URLs are omitted.

## Network and workload configuration

### Hub peerings connected

![Two hub peerings](../evidence/01-connected-hub-peerings.png)

### Private VMs

Core:

![Core VM networking](../evidence/02-core-private-vm.png)

Cards:

![Cards VM networking](../evidence/03-cards-private-vm.png)

### Effective routes

Core:

![Core effective routes](../evidence/04-core-effective-routes.png)

Cards:

![Cards effective routes](../evidence/05-cards-effective-routes.png)

## Connectivity and firewall decisions

Core-to-Cards HTTPS returned HTTP 200 from a temporary test service. The test used curl -k, so it demonstrated reachability rather than trusted certificate validation.

![Successful HTTPS test](../evidence/06-interspoke-https.png)

The consolidated network log shows TCP 443 allowed (3 records) and TCP 22 denied (7 records).

![Network log allow and deny](../evidence/07-network-rule-results.png)

Application logs show Microsoft and GitHub allowed and Google denied from the Core VM.

![Application log allow and deny](../evidence/09-application-rule-results.png)

## Centralized monitoring

The selected 24-hour view captured 250 records (240 application and 10 network).

![Firewall structured logs workbook](../evidence/08-firewall-workbook.png)

Application breakdown: 5 allow and 235 deny. Network breakdown: 3 allow and 7 deny. Background requests contribute to the counts; these are not unique connection counts or incidents.

## Validation boundaries

- Both workload VMs were reached using the shared Bastion, without a public VM IP.
- The temporary TLS test server was stopped after the lab.
- Independently initiated reverse HTTPS and approved Cards-to-internet access were not independently tested.
- Ubuntu update destinations were denied; this is an identified operational limitation.
- The screenshots are a historical lab snapshot. Querying a live workspace requires an active deployment and retained logs.
