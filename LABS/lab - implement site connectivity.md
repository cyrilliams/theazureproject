# Azure Site Connectivity: VNet Peering, Routing, and Private DNS

> **Project:** Connect segmented Azure virtual networks  
> **Platform:** Microsoft Azure  
> **Services:** Virtual Networks, VNet Peering, Route Tables, Private DNS Zones, Network Watcher  
> **Level:** Intermediate networking lab

## Project Overview

**Objective:** Establish private connectivity between two segmented Azure VNets, verify communication between virtual machines, explore custom routing through a network virtual appliance (NVA), and configure private hostname resolution.

### Skills Covered

- **Networking:** VNets, subnets, private IP addressing, and VNet peering
- **Routing:** Route tables, user-defined routes (UDRs), next hops, and NVAs
- **Security:** NSGs, ASGs, segmentation, and traffic inspection concepts
- **DNS:** Private DNS zones and A records
- **Troubleshooting:** Network Watcher, `Test-NetConnection`, and `nslookup`

---

## 1. Prepare the Azure Environment

The resource group contains:

- Two VNets with two subnets each
- An Application Security Group (ASG)
- A Network Security Group (NSG)
- Public and private DNS zones

![Azure lab resources](https://github.com/user-attachments/assets/579ad6d7-73c9-4a5a-9792-9cd983111914)

### Deploy Two Virtual Machines

Create one VM in each VNet:

| Virtual machine | Virtual network | Example private IP |
|---|---|---|
| `CoreServicesVM` | `CoreServicesVnet` | `10.20.30.4` |
| `ManufacturingVM` | `ManufacturingVnet` | `10.30.30.4` |

1. Create the first VM using the default disk configuration.
2. Under **Networking**, select `CoreServicesVnet` and its intended subnet.
3. Create the second VM and assign it to `ManufacturingVnet` and the appropriate subnet.

![Create CoreServices VM](https://github.com/user-attachments/assets/90e8d885-bdb9-406a-a8a3-2943262f64ba)

![Select CoreServices network and subnet](https://github.com/user-attachments/assets/cd93de5f-5a60-4e8f-9939-51edf1eb7b4b)

![Create Manufacturing VM](https://github.com/user-attachments/assets/118d4f73-064a-40b2-9e5a-ffde4c8080d0)

> **Note:** Verify the VNet address ranges do not overlap. Use private connectivity for VM-to-VM testing; public IP addresses are not required for this test.

---

## 2. Establish a Baseline Connectivity Test

Before configuring peering, test communication between the VMs.

1. Open **Network Watcher**.
2. Navigate to **Network diagnostic tools → Connection troubleshoot**.
3. Select the source VM and destination VM.
4. Set **Protocol: TCP** and **Destination port: 3389** (RDP).
5. Run the diagnostic test.

![Network Watcher](https://github.com/user-attachments/assets/8bb6a0a4-2334-4e2a-a491-01d0ef7cbccd)

![Connection troubleshoot navigation](https://github.com/user-attachments/assets/cc7af277-3fa8-4dc6-be32-3facabeafd57)

![Configure initial connectivity test](https://github.com/user-attachments/assets/30c05590-db7d-4c25-a1de-d74a68442ceb)

![Initial failed test](https://github.com/user-attachments/assets/3d3694f3-8628-402c-963e-163ae244d652)

**Observed result:** The test failed before connectivity was configured. The VNets were not yet peered, so there was no default private route between them.

> A failed TCP test can also be caused by NSG rules, the guest firewall, or a service not listening on the destination port. Peering is necessary here but does not automatically permit every connection.

---

## 3. Configure VNet Peering

VNet peering allows private IP communication between VNets over Azure's backbone network.

1. Open **CoreServicesVnet → Settings → Peerings → Add**.
2. Select **Virtual network peering**, not subnet peering.
3. Choose `ManufacturingVnet` as the remote VNet.
4. Configure both local and remote peering settings.

### Remote VNet Peering

- Allow `ManufacturingVnet` to access `CoreServicesVnet`.
- Enable **Allow forwarded traffic** only if the design requires traffic forwarded by an NVA or similar device.

![Remote peering settings](https://github.com/user-attachments/assets/32436ff2-28d9-4272-a52d-a3eb6431a118)

### Local VNet Peering

- Allow `CoreServicesVnet` to access `ManufacturingVnet`.
- Configure forwarded traffic as required for the intended design.
- Select **Add**.

![Local peering settings](https://github.com/user-attachments/assets/024e7927-492d-4d1a-a05f-425cee04c654)

### Verify the Peerings

Check the **Peerings** page in both VNets and confirm the peering status is **Connected**.

![CoreServices peering status](https://github.com/user-attachments/assets/379365f6-c121-4372-9568-efdcdb909844)

![Manufacturing peering status](https://github.com/user-attachments/assets/4ad0e6b2-fdb2-4ae0-b7b3-7c7d52966f08)

![Peered network topology](https://github.com/user-attachments/assets/59006189-967a-40dd-9f9d-d2fcac095839)

**Why this matters:** Peering provides routes between non-overlapping VNet address spaces without requiring public IP connectivity. It does not override NSGs or guest OS firewalls.

---

## 4. Verify VM-to-VM Connectivity

### Identify the Destination VM's Private IP

Open **CoreServicesVM → Networking → Network settings** and locate its private IP address.

For this lab:

- `CoreServicesVM`: `10.20.30.4`
- Core subnet: `10.20.30.0/24`

![CoreServicesVM private IP](https://github.com/user-attachments/assets/40d1de46-5874-4001-934f-9a02850abdc5)

### Test from ManufacturingVM

Open **ManufacturingVM → Operations → Run command → RunPowerShellScript** and run:

```powershell
Test-NetConnection 10.20.30.4 -Port 3389
```

![Successful PowerShell connectivity test](https://github.com/user-attachments/assets/7a065293-a1a3-4a7a-95b1-8cf343a6acb6)

Observed output:

```text
ComputerName     : 10.20.30.4
RemoteAddress    : 10.20.30.4
RemotePort       : 3389
InterfaceAlias   : Ethernet
SourceAddress    : 10.30.30.4
TcpTestSucceeded : True
```

**Result:** `TcpTestSucceeded : True` confirms that `ManufacturingVM` established a TCP connection to port 3389 on `CoreServicesVM`.

### Confirm Using Network Watcher

Repeat the test in **Network Watcher → Connection troubleshoot**, selecting the VMs and TCP port `3389`.

![Retest configuration](https://github.com/user-attachments/assets/8b7d2958-307a-49a6-94ba-7495fc3cea57)

![Successful Network Watcher diagnostics](https://github.com/user-attachments/assets/4915dfc7-1ce6-4fa9-b56a-5420b0adff24)

**Result:** The diagnostic tests succeeded after peering was configured.

---

## 5. Explore Custom Routing with a Route Table

The next objective is to demonstrate how traffic from a perimeter subnet could be directed through a **network virtual appliance (NVA)** before reaching internal services.

![Perimeter subnet configuration](https://github.com/user-attachments/assets/67275e70-5ecc-4dbb-a9b2-89b6a5b6e387)

### Create a Route Table

1. Search Azure for **Route tables**.
2. Select **Create**.
3. Choose the appropriate subscription, resource group, region, and route table name.
4. Select **Review + create**.

![Route tables service](https://github.com/user-attachments/assets/5166ad39-1c17-4084-99a2-86daaccdbd62)

![Create route table](https://github.com/user-attachments/assets/9c0c505c-839b-44d6-8fda-2cd7ca512368)

### Add a User-Defined Route

Open the new route table and navigate to **Settings → Routes → Add**.

| Setting | Value |
|---|---|
| Destination type | IP addresses / CIDR range |
| Destination prefix | Target internal subnet or VNet address range |
| Next hop type | Virtual appliance |
| Next hop address | Private IP of the NVA or firewall |

![Custom route settings](https://github.com/user-attachments/assets/187cd3ff-be09-401f-b8eb-33587ab30770)

**Important:** A route table by itself does not route traffic through a firewall. To make this operational:

1. Deploy and configure a functioning NVA or Azure Firewall.
2. Use its actual reachable private IP as the next hop.
3. Associate the route table with the **source subnet** that should use it.
4. Configure the NVA to forward traffic and permit the required flows.
5. Validate return routes, NSGs, and effective routes to avoid asymmetric routing.

Do **not** point production traffic at a nonexistent next-hop IP. The screenshots demonstrate route configuration, not proof of an operational inspection path.

### Example: Perimeter / DMZ Segmentation

Suppose a public web server in a perimeter subnet needs to access internal databases, Active Directory, or backend APIs.

**Without inspection:** Web server → Internal network

**With an NVA:** Web server → Firewall/NVA → Internal network

The NVA can inspect traffic, enforce access policies, and log connections. This pattern supports controlled communication between segmented workloads.

---

## 6. Configure Private DNS Resolution

**Objective:** Resolve the internal hostname `corevm.privatevnet.cyriltest.site` to `10.20.30.4` instead of relying on the IP address directly.

### Create the A Record

1. Open the existing Azure **Private DNS zone**: `privatevnet.cyriltest.site`.
2. Navigate to **DNS Management → Recordsets → Add**.
3. Create an **A** record:

   | Setting | Value |
   |---|---|
   | Record name | `corevm` |
   | Record type | `A` |
   | IP address | `10.20.30.4` |

![Private DNS recordsets](https://github.com/user-attachments/assets/0b2bca77-3c73-4a07-a76c-a79eb50124eb)

![Create private DNS A record](https://github.com/user-attachments/assets/99914303-17b8-4fb0-9b1d-ffc7dccddbbb)

### Link the DNS Zone to Both VNets

For VMs in both networks to resolve the private zone, ensure it has **virtual network links** to `CoreServicesVnet` and `ManufacturingVnet` (assuming the VMs use Azure-provided DNS).

> **Key distinction:** VNet peering does not automatically share Private DNS zone resolution. Virtual network links are configured separately. If custom DNS servers are in use, configure appropriate forwarding instead.

### Test Name Resolution

On **ManufacturingVM**, navigate to **Operations → Run command → RunPowerShellScript** and execute:

```powershell
nslookup corevm.privatevnet.cyriltest.site
```

![Run nslookup](https://github.com/user-attachments/assets/93343bff-b829-499d-a72e-c7daea4412f8)

![Successful DNS lookup](https://github.com/user-attachments/assets/5d1531ec-362f-463f-b31d-633e95619439)

**Result:** The hostname resolves to the CoreServices VM's private IP.

> **DNS vs. connectivity:** A successful `nslookup` confirms name resolution, not that TCP traffic is allowed. To test both together, run `Test-NetConnection corevm.privatevnet.cyriltest.site -Port 3389`.

---

## 7. Troubleshooting Checklist

| Symptom | What to check |
|---|---|
| Peering not connected | Both peering configurations, VNet address-space overlap, and peering status |
| TCP port 3389 fails | NSG rules, Windows Firewall, RDP listener, source/destination IPs, effective routes |
| Network Watcher reports unreachable | Connection troubleshoot details, next hop, effective security rules |
| Traffic fails after adding a UDR | Route table subnet association, NVA IP, IP forwarding, return routing |
| `nslookup` fails | Private DNS A record, VNet links, Azure-provided vs. custom DNS configuration |
| DNS works but TCP fails | Routing, NSGs, and guest firewall rather than DNS alone |

---

## Project Summary

| Component | Purpose / result |
|---|---|
| `CoreServicesVnet` | Hosts `CoreServicesVM` (`10.20.30.4`) |
| `ManufacturingVnet` | Hosts `ManufacturingVM` (`10.30.30.4`) |
| VNet peering | Enables private network connectivity |
| Network Watcher | Validates TCP connectivity between VMs |
| Route table / UDR | Demonstrates routing toward a virtual appliance |
| Private DNS zone | Resolves `corevm.privatevnet.cyriltest.site` |

### Outcome

- **Verified:** TCP connectivity between the two VMs after VNet peering.
- **Verified:** Internal hostname resolution using Azure Private DNS.
- **Configured / explored:** Custom route toward a virtual appliance as a traffic-inspection design pattern; end-to-end NVA forwarding was not demonstrated.

**Skills demonstrated:** Azure VNet segmentation, private connectivity, peering, connectivity diagnostics, custom routing concepts, and private DNS administration.

> **Lab cleanup:** Delete unused VMs and networking resources when finished to avoid ongoing Azure charges.
