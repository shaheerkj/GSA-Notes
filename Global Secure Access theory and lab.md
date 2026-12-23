# Global Secure Access: theory and lab

Dec 22, 2026 · @Jamshaid

Global Secure Access (GSA) is Microsoft’s Security Service Edge: a cloud checkpoint that user traffic passes through, where Entra ID decides what is allowed. It covers three kinds of traffic: Microsoft 365, private apps, and the open internet.

## The idea in one page

Classic security trusts a network location: once the VPN connects, you are “inside”. GSA trusts an identity instead. Each connection is tied to a user, a device and a Conditional Access decision, wherever the device is.

Hold on to four sentences and the rest of this note falls into place:

1. **The client captures traffic.** An agent on the device picks out the traffic that matches a rule and tunnels it to Microsoft.
2. **Forwarding profiles say which traffic.** There are three you manage: Microsoft, Private and Internet.
3. **Conditional Access says who, and under what conditions.** GSA reuses the policy engine you already know.
4. **The profile sets the license.** The Microsoft profile comes with Entra ID P1. The other two are paid add-ons.

Two product names sit under the GSA umbrella:

| Product | Replaces | Protects |
| --- | --- | --- |
| Microsoft Entra Internet Access | Web proxy / secure web gateway | Outbound traffic to the internet, SaaS and Microsoft 365 |
| Microsoft Entra Private Access | VPN | Inbound access to internal apps on any TCP or UDP port |

Microsoft Defender for Cloud Apps is the third piece of Microsoft’s wider SSE story. It is the CASB, and it is licensed and managed separately. ([Microsoft overview](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access))

## Architecture and components

Traffic enters from a device or a branch, is checked at Microsoft’s edge, and leaves for one of three destinations.

*Diagram: Every connection passes one identity-aware edge before its destination (GSA architecture · 2 ways in, 3 profiles, 3 destinations)*

+ Global Secure Access edge
  + 1\. Microsoft profile · Exchange, SharePoint, Teams
  + 2\. Private profile · Quick Access, per-app access
  + 3\. Internet profile · Web filtering, TLS inspection
+ Microsoft Entra ID · Conditional Access decides who gets in
+ GSA client · All three profiles
+ Remote network · IPsec, not Private
+ Microsoft 365
+ Private apps · via your connector
+ Internet and SaaS
+ Microsoft Entra ID → Global Secure Access edge
+ GSA client → Global Secure Access edge
+ Remote network → Global Secure Access edge
+ 1\. Microsoft profile → Microsoft 365
+ 2\. Private profile → Private apps
+ 3\. Internet profile → Internet and SaaS

Private apps are the only destination where you install something: the connector.

### The components

| Component | Where it runs | What it does |
| --- | --- | --- |
| GSA client | User’s device (Windows, macOS, iOS, Android) | Captures matching traffic and tunnels it to the edge |
| Remote network | Branch router or firewall | Sends a whole site’s traffic over IPsec, with no client on each device |
| Service edge | Microsoft’s network: 70 regions, 190+ edge locations | Ends the tunnel, applies policy, writes logs |
| Traffic forwarding profile | Entra admin center | Defines which traffic is captured, and for whom |
| Private network connector | Your Windows Server | Makes outbound connections to the edge and relays to private apps |
| Connector group | Entra admin center | Ties apps to the connectors that can reach them |
| Security profile | Entra admin center | Bundles filtering policies so Conditional Access can apply them |
| Conditional Access | Entra ID | Decides who gets a token, and which security profile applies |

On iOS and Android the client is part of the Microsoft Defender app.

### What happens on one connection

1. The user signs in to Windows, and the client gets GSA tokens from Entra ID.
2. The client downloads the user’s forwarding profiles.
3. An app opens a connection. The client compares the destination with its rules, in priority order.
4. No match: the traffic goes straight out as normal. Match: it is tunneled to the nearest edge.
5. The edge checks the token and the policy, then blocks, inspects or forwards.
6. The result lands in the traffic log with user, device, process and destination.

### The connector

The connector makes **outbound** connections only, so you open no inbound ports and publish no VPN gateway. It is the same connector that Entra application proxy uses. The difference is scope: application proxy publishes web apps, while Private Access carries any TCP or UDP port.

- Runs on Windows Server 2016 or later, with .NET Framework 4.7.2+ and TLS 1.2.
- Needs outbound 443 and 80. Do not run TLS inspection on its traffic.
- Private Access needs connector version 1.5.3417.0 or later.
- Use at least two connectors per group in production, so one can fail or be patched.

([Connector requirements](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors))

### The Windows client

The type of device registration decides what the client can do:

| Device state | Microsoft | Private | Internet |
| --- | --- | --- | --- |
| Entra joined | Yes | Yes | Yes |
| Entra hybrid joined | Yes | Yes | Yes |
| Entra registered (BYOD) | No | Yes | No |

It supports 64-bit Windows 11 and Windows 10 LTSC 2021 or newer. Azure Virtual Desktop multi-session is not supported. ([Client requirements](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-windows-client))

## Traffic forwarding profiles

A forwarding profile answers one question: should this packet go to GSA? It does not allow or block anything by itself.

Profiles are checked in a fixed order: Microsoft, then Private, then Internet. Traffic that matches none of them leaves the device normally.

|  | Microsoft | Private | Internet |
| --- | --- | --- | --- |
| Captures | Exchange Online, SharePoint, Teams and other Microsoft services | Whatever you define in Quick Access and per-app access | Public internet, minus Microsoft destinations |
| Rules come from | A prepopulated list, set to forward or bypass per workload | Your application segments | A prepopulated list, plus custom bypass rules |
| GSA client | Yes | Yes | Yes |
| Remote network | Yes | No | Yes |
| License | Entra ID P1 or P2 | P1/P2 + Private Access | P1/P2 + Internet Access |

Three details that catch people out:

- **Internet alone is not everything.** The Internet profile skips Microsoft destinations. For full coverage, enable the Microsoft profile too.
- **There is a hidden fourth profile.** A system profile for Entra sign-in and Graph traffic turns on whenever any other profile is on. You cannot see or disable it in the portal.
- **Profiles are assigned.** You target users, groups, devices and platforms. If several profiles of one type apply, only the one with the highest priority is used.

Custom Private Access profiles (up to 10) are in preview. ([Traffic forwarding concepts](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-forwarding))

## The three services in depth

### Internet Access for Microsoft services

This is the part included with Entra ID P1. It is less about filtering and more about protecting tokens and tenants.

| Feature | Problem it solves |
| --- | --- |
| Compliant network check | A stolen token or password is useless off your network. Conditional Access can require that sign-in comes through GSA. |
| Universal tenant restrictions | A user signs in to a *different* company’s tenant from your device and uploads data there. |
| Source IP restoration | Through a proxy, every sign-in would show the proxy’s IP. This keeps the user’s real IP in the sign-in log. |
| Enriched Microsoft 365 logs | Adds device and original IP to SharePoint Online audit events. |

“Compliant network” is not “compliant device”. The first means the traffic came through your tenant’s GSA. The second is Intune’s verdict on the device.

Universal tenant restrictions read the tenant restrictions v2 policy in cross-tenant access settings. GSA adds that policy to the traffic for you, so no proxy has to inject a header.

### Internet Access for all traffic

This is the secure web gateway. Policies are built in layers, and the layering is what most people find confusing:

1. **Rule:** match a web category, FQDN or URL.
2. **Web content filtering policy:** a set of rules with an allow or block action.
3. **Security profile:** groups policies, each link and profile having a priority.
4. **Conditional Access policy:** delivers the security profile to users, as a session control.

The **baseline profile** is the exception. It has priority 65000 (evaluated last), needs no Conditional Access policy, and applies to all Internet Access traffic, including remote networks. Use it for company-wide minimums.

Without TLS inspection, the edge sees only the host name from the TLS handshake (SNI). That is enough to block `reddit.com`, but not one page on it.

| Needs TLS inspection for HTTPS | Works without it |
| --- | --- |
| Full URL filtering | Web category filtering by host name |
| HTTP method rules (block POST, allow GET) | FQDN filtering |
| Source type rules (AI agent or user) | Cloud firewall rules on IP and port |
| Custom HTTP headers, content inspection |  |

TLS inspection works by re-signing each site’s certificate, so clients must trust the signing CA. You can bring your own CA, or use a Microsoft-managed one (preview).

### Private Access

This is the VPN replacement. You define **application segments**: a destination (IP, range or FQDN), a port and a protocol. There are two ways to publish them:

|  | Quick Access | Per-app access |
| --- | --- | --- |
| Think of it as | One big app holding whole ranges | One enterprise app per workload |
| Segments | Up to 500 | Up to 500 per app |
| Assignment and Conditional Access | One set for everything | Separate for each app |
| Typical use | Day one of a VPN migration | The target state |
| If both cover a destination | Loses | Wins |

The usual migration path is broad to narrow. Start with Quick Access on the VPN’s ranges, use application discovery to see what people really use, then move each workload to its own app.

**Private DNS** lets users reach internal names. You add a suffix such as `corp.lab`. The client then sends those lookups through the edge to a connector, which asks your internal DNS server.

The client gives the app a synthetic IP rather than the real one, and that steers the connection into the tunnel. Seeing an odd address in a lookup is therefore normal. ([Private name resolution](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-name-resolution))

Two assignment traps: nested groups do not work, and assignments do not carry over when you move a segment from Quick Access to its own app. ([Per-app access](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-per-app-access))

## Conditional Access, CAE and logs

Conditional Access connects to GSA in four different places. Naming which one you mean avoids most confusion.

| You want to | Where in the policy | Setting |
| --- | --- | --- |
| Require GSA before signing in to apps | Network | Exclude **All Compliant Network locations**, then block |
| Protect all internet traffic | Target resources | **All internet resources with Global Secure Access** |
| Apply web filtering to a group | Session | **Use Global Secure Access security profile** |
| Protect a private app | Target resources | The Quick Access or per-app enterprise app |

Limits worth knowing:

- The compliant network check does not work for Private Access apps.
- Conditional Access for private traffic is set on the app, not on the profile.
- Remote network traffic has no user identity. Only the baseline profile applies to it.

### Universal Continuous Access Evaluation

A GSA token lives 60 to 90 minutes. Universal CAE stops you waiting for it to expire. When something changes, Entra ID signals GSA, and the user has 2 minutes to sign in again before the tunnels drop.

- **User signals:** account disabled or deleted, password changed, MFA enabled, sessions revoked, high user risk.
- **Device signals:** device disabled, deleted or no longer compliant.

It also covers apps that know nothing about CAE, because the control sits on the network path. It works on the Windows client from version 1.8.239.0. Risk and device compliance signals only act if a matching Conditional Access policy exists. ([Universal CAE](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-universal-continuous-access-evaluation))

### Logs

| Log | Answers | Where |
| --- | --- | --- |
| Traffic logs | Who connected to what, from which process, allowed or blocked | **Global Secure Access** > **Monitor** > **Traffic logs** |
| Sign-in logs | Which Conditional Access policy applied, and from which IP | Entra ID sign-in logs |
| Audit logs | Who changed the GSA configuration | Entra ID audit logs |
| Enriched Microsoft 365 logs | SharePoint activity with device context | `NetworkAccessTraffic` joined to `OfficeActivity` in Sentinel |

For retention and detection, export the `NetworkAccessTrafficLogs` category to Log Analytics or Sentinel. ([Enriched logs](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-enriched-logs))

## Licensing

Every GSA user needs Entra ID P1 or P2. That alone covers Microsoft traffic. Private apps and general internet traffic each need an add-on on top.

### Ways to buy it

| License | Microsoft traffic | Internet | Private | Also includes | List price, per user per month |
| --- | --- | --- | --- | --- | --- |
| Entra ID P1 or P2 | Yes | No | No | Conditional Access | Often already owned |
| Entra Internet Access | Through P1 | Yes | No |  | $5 |
| Entra Private Access | Through P1 | No | Yes |  | $5 |
| Entra Global Secure Access | Through P1 | Yes | Yes |  | Not confirmed |
| Entra Suite | Through P1 | Yes | Yes | ID Governance, ID Protection, Verified ID | $12 |
| Microsoft 365 E7 | Yes | Yes | Yes | Entra Suite, M365 E5, Copilot, Agent 365 | Not confirmed |

The combined Entra Global Secure Access license has been sold since 2 November 2026. It is a new way to buy, not a new product, and the two standalone licenses remain. ([Microsoft announcement](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/global-secure-access-private-access-and-internet-access-in-one-offering/4569098))

The dollar figures are US list prices reported by licensing sites, not taken from Microsoft directly. Confirm them on [Microsoft’s pricing page](https://www.microsoft.com/security/business/microsoft-entra-pricing) before you quote a client.

Plans that already include P1 are Microsoft 365 Business Premium, E3, F1 and F3, and EMS E3. Microsoft 365 E5 includes P2. The add-ons sit on top of any of them.

### Feature by license

| Feature | P1 / P2 | Internet Access | Private Access |
| --- | --- | --- | --- |
| Clients: Windows, macOS, iOS, Android | Yes | Yes | Yes |
| Traffic logs | Yes | Yes | Yes |
| Universal CAE | Yes | Yes | Yes |
| Compliant network check | Yes |  |  |
| Universal tenant restrictions | Yes |  |  |
| Source IP restoration | Yes |  |  |
| Enriched Microsoft 365 logs | Yes |  |  |
| Universal Conditional Access | Yes | Yes |  |
| Remote networks | Yes | Yes |  |
| Web category and FQDN filtering |  | Yes |  |
| TLS inspection |  | Yes |  |
| Threat intelligence filtering |  | Yes |  |
| Network DLP |  | Yes |  |
| Prompt injection protection, shadow AI discovery |  | Yes |  |
| Quick Access and per-app access |  |  | Yes |
| Private DNS |  |  | Yes |
| Application discovery |  |  | Yes |
| Kerberos single sign-on to private apps |  |  | Yes |

([Microsoft’s full feature table](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access))

### Rules that are easy to miss

- **Remote networks need 50 licenses.** P1 and Internet Access licenses count together. 50 to 99 licenses give 500 Mbps for the tenant, and 100 to 499 give 1,000 Mbps. ([Bandwidth table](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-remote-network-connectivity))
- **AI agent controls** also need a Microsoft Agent 365 license.
- **Guests** have their own [licensing rules](https://learn.microsoft.com/en-us/entra/global-secure-access/reference-licensing-guest-users).
- **Risk-based policies** (user risk = high) need ID Protection, which comes with P2 or the Entra Suite, not P1.
- **The Entra Suite trial needs P1 first.** It will not start on a free tenant. ([Trial prerequisites](https://learn.microsoft.com/en-us/entra/fundamentals/try-microsoft-entra-suite))

### Which license answers which client need

| The client says | Minimum license |
| --- | --- |
| “Stop stolen tokens being used against our M365” | P1 |
| “Stop staff signing in to other tenants on our laptops” | P1 |
| “Retire our VPN” | P1 + Private Access |
| “Replace our web proxy” | P1 + Internet Access |
| “Both of those” | P1 + the combined GSA license |
| “Both, plus access reviews and lifecycle workflows” | P1 + Entra Suite |

### Admin roles

| Role | Needed for |
| --- | --- |
| Global Secure Access Administrator | All GSA settings |
| Application Administrator | Connectors, Quick Access, per-app access |
| Conditional Access Administrator | Conditional Access policies |
| Security Administrator | Tenant restrictions, log export |

## Lab overview

You will build a small “company network” in Azure and a remote laptop at home, then connect them using GSA only. Each exercise ends with a test that proves the control works.

The steps follow Microsoft’s documentation as of December 2026, but have not been run end to end in a live tenant. Portal labels move often, so trust the screen if a name differs.

**Use a test tenant, never your employer’s.** Several settings are tenant-wide, and a wrong Conditional Access policy can lock everyone out.

| Exercise | What you learn | License | Rough time |
| --- | --- | --- | --- |
| 0. Prepare the tenant | Users, groups, roles | P1 | 30 min |
| 1. Build the machines | Lab network and client | None | 60 min |
| 2. Microsoft traffic | Client, profiles, logs | P1 | 30 min |
| 3. Compliant network | Token theft protection | P1 | 30 min |
| 4. Tenant restrictions (optional) | Data exfiltration control | P1 | 30 min |
| 5. Quick Access | Replacing a VPN | Private Access | 45 min |
| 6. Private DNS | Internal names | Private Access | 20 min |
| 7. Per-app access | Segmentation | Private Access | 40 min |
| 8. Web filtering | Security profiles and priority | Internet Access | 45 min |
| 9. TLS inspection (optional) | Seeing inside HTTPS | Internet Access | 45 min |
| 10. Logs and KQL | Investigation | P1 | 30 min |
| 11. Universal CAE | Cutting access live | Any of the above | 15 min |
| 12. Clean up | Safe removal order |  | 20 min |

**To keep cost down:** exercises 0 to 4 need only P1. Do those first, and start the Entra Suite trial only when you are ready for exercise 5, so the trial clock covers just the part that needs it.

### Lab layout

| Machine | Where | Role |
| --- | --- | --- |
| `SRVCORP01` | Azure VM, `10.10.1.4` | Connector, web server, file share, RDP target |
| `CLIENT01` | Virtual machine on your own PC | Remote employee’s laptop with the GSA client |

The client has no VPN and no route to `10.10.1.0/24`. If it reaches the server’s private IP, GSA is the only explanation.

## Exercise 0: Prepare the tenant

1. Confirm the tenant has Entra ID P1: **Entra ID** > **Overview**, then check the license line.
2. Create three users: `gsa.alice`, `gsa.bob` and `breakglass`. Use the tenant’s `onmicrosoft.com` domain.
3. Give `breakglass` the Global Administrator role and a long random password. Store it offline and set up its MFA method.
4. Create a security group `GSA-Lab-Users` and add Alice and Bob **directly**. Nested groups do not work with GSA apps.
5. Assign a P1 license to Alice and Bob.
6. Give your own admin account these roles: Global Secure Access Administrator, Application Administrator, Conditional Access Administrator and Security Administrator.
7. If Security Defaults is on, turn it off. Conditional Access cannot run beside it. Then create one policy requiring MFA for all users except `breakglass`, so you do not lose that protection.

**Verify:** Alice can sign in to `https://myapps.microsoft.com` and is asked for MFA.

## Exercise 1: Build the machines

### 1a. The company server

Open Azure Cloud Shell (Bash). Set `MYIP` to your home public IP. Do not look it up from inside Cloud Shell, because that returns Azure’s address.

```bash
RG=rg-gsa-lab
LOC=uaenorth            # any region near you
MYIP="<your-home-public-ip>"

az group create -n $RG -l $LOC
az network vnet create -g $RG -n vnet-corp \
  --address-prefix 10.10.0.0/16 \
  --subnet-name snet-servers --subnet-prefix 10.10.1.0/24

# Prompts for the local admin password
az vm create -g $RG -n SRVCORP01 --image Win2022Datacenter \
  --size Standard_B2s --admin-username labadmin \
  --vnet-name vnet-corp --subnet snet-servers \
  --private-ip-address 10.10.1.4 \
  --public-ip-sku Standard --nsg-rule NONE

# RDP from your home IP only, for setup
az network nsg rule create -g $RG --nsg-name SRVCORP01NSG \
  -n setup-rdp --priority 100 --direction Inbound --access Allow \
  --protocol Tcp --destination-port-ranges 3389 \
  --source-address-prefixes $MYIP

# Internal DNS zone, visible only inside vnet-corp
az network private-dns zone create -g $RG -n corp.lab
az network private-dns link vnet create -g $RG -n link-corp \
  -z corp.lab -v vnet-corp -e false
az network private-dns record-set a add-record -g $RG \
  -z corp.lab -n intranet -a 10.10.1.4
az network private-dns record-set a add-record -g $RG \
  -z corp.lab -n files -a 10.10.1.4
```

RDP to the server’s public IP and run this in an elevated PowerShell:

```powershell
# Internal website
Install-WindowsFeature Web-Server
'<h1>Contoso intranet: you reached the private network</h1>' |
  Set-Content C:\inetpub\wwwroot\index.html

# File share and a local user to open it
$pw = Read-Host 'Password for labuser' -AsSecureString
New-LocalUser labuser -Password $pw
New-Item C:\Finance -ItemType Directory | Out-Null
'Q4 numbers' | Set-Content C:\Finance\q4.txt
New-SmbShare -Name Finance -Path C:\Finance -ReadAccess "$env:COMPUTERNAME\labuser"
Enable-NetFirewallRule -DisplayGroup 'File and Printer Sharing'

# Strong crypto for the connector, then restart
$net = 'HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319'
Set-ItemProperty $net -Name SystemDefaultTlsVersions -Value 1 -Type DWord
Set-ItemProperty $net -Name SchUseStrongCrypto -Value 1 -Type DWord
Restart-Computer
```

Windows Server 2022 has TLS 1.2 on by default. On an older version, run Microsoft’s [full TLS 1.2 script](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors) instead.

**Verify:** on the server, `http://intranet.corp.lab` shows the intranet page.

### 1b. The remote laptop

1. Create a Windows 11 Enterprise or Pro VM in Hyper-V, VMware or VirtualBox. Microsoft’s 90-day Enterprise evaluation image works.
2. Do not install the GSA client on your physical PC. It is not supported on a machine that hosts VMs.
3. In Hyper-V, turn off Enhanced Session for this VM, since it uses RDP and the client does not support concurrent sessions.
4. Join it to Entra ID: **Settings** > **Accounts** > **Access work or school** > **Connect** > **Join this device to Microsoft Entra ID**. Sign in as Alice.
5. Restart, then sign in to Windows as Alice.
6. In an elevated PowerShell, prepare the network settings and restart:

```powershell
# Prefer IPv4: the client does not capture IPv6
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters' `
  -Name DisabledComponents -Value 0x20 -Type DWord

# Turn off Secure DNS and the built-in DNS client in Edge
$edge = 'HKLM:\SOFTWARE\Policies\Microsoft\Edge'
New-Item $edge -Force | Out-Null
Set-ItemProperty $edge -Name DnsOverHttpsMode -Value 'off'
Set-ItemProperty $edge -Name BuiltInDnsClientEnabled -Value 0 -Type DWord

Restart-Computer
```

**Verify:** `dsregcmd /status` shows `AzureAdJoined : YES`. Then confirm the starting point, that the company network is unreachable:

```powershell
Test-NetConnection 10.10.1.4 -Port 80     # TcpTestSucceeded : False
Resolve-DnsName intranet.corp.lab         # fails
```

Save this output. It is the “before” picture.

## Exercise 2: Microsoft traffic

Goal: get Microsoft 365 traffic flowing through GSA, and learn to read the client.

1. In `https://entra.microsoft.com`, open **Global Secure Access**. If you see an activation prompt, activate the tenant.
2. Go to **Connect** > **Traffic forwarding** and turn on the **Microsoft traffic** profile.
3. In the profile’s user and group assignments, assign `GSA-Lab-Users`.
4. On `CLIENT01`, sign in to the portal and go to **Connect** > **Client download**. Download and run the Windows client.
5. Wait for the tray icon to show **Connected**.

**Explore the client.** Right-click the tray icon and open **Advanced diagnostics**:

| Tab | What to look for |
| --- | --- |
| Health check | Every line passes. Fix any failure here before going on. |
| Forwarding profile | The rules the client received. Lower priority numbers win. |
| Policy tester (same tab) | Type `outlook.office365.com`, then `example.com`. Which one is tunneled? |
| Traffic | Start collecting, browse, and watch live connections. |

**Verify:** open Outlook on the web and SharePoint, wait a few minutes, then check **Monitor** > **Traffic logs**. You should see entries for Alice with traffic type Microsoft 365. `example.com` should not appear, because the Internet profile is off.

## Exercise 3: Require the compliant network

Goal: make Alice’s credentials useless anywhere GSA is not running.

1. Go to **Global Secure Access** > **Settings** > **Session management** > **Adaptive access**. Turn on **Enable Conditional Access Signaling for Microsoft Entra ID**. This also enables source IP restoration.
2. Go to **Entra ID** > **Conditional Access** > **Named locations**. Confirm **All Compliant Network locations** now exists.
3. Create a new policy named `LAB - Block outside compliant network`:
   - **Users:** include `GSA-Lab-Users`. Exclude `breakglass` and your admin account.
   - **Target resources:** All resources. Exclude Microsoft Intune and Microsoft Intune Enrollment if you use Intune.
   - **Network:** Configure = Yes. Include **Any location**. Exclude **All Compliant Network locations**.
   - **Grant:** Block access.
4. Set it to **Report-only** first. Sign in as Alice, and check the policy’s result on the **Report-only** tab of the sign-in log entry.
5. When the result is what you expect, set the policy to **On**.

**Verify:**

| Test as Alice | Expected |
| --- | --- |
| `CLIENT01`, client connected, open My Apps | Works |
| `CLIENT01`, client disabled from the tray, new InPrivate window | “You can’t access this right now” |
| Your physical PC, no client, correct password and MFA | Blocked |
| Sign-in log, IP address column | Your home IP, not a Microsoft edge IP |

The third row is the important one. Correct credentials plus MFA still fail, which is what defeats phishing kits that steal session tokens.

Sessions already open keep running until they next need a token, so always test in a fresh InPrivate window. ([Microsoft guide](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-compliant-network))

Re-enable the client before you go on.

## Exercise 4: Universal tenant restrictions (optional)

Goal: stop Alice using this laptop to sign in to another company’s tenant. You need a user in a second test tenant.

1. Go to **Entra ID** > **External Identities** > **Cross-tenant access settings** > **Default settings**.
2. Under **Tenant restrictions**, edit the defaults and create the policy. Block all external users and groups, and all external applications.
3. Go to **Global Secure Access** > **Settings** > **Session management** > **Universal Tenant Restrictions**. Turn on **Enable Tenant Restrictions for Microsoft Entra ID and Microsoft Graph**.

**Verify:** on `CLIENT01`, open an InPrivate window and sign in to `https://myapps.microsoft.com` with the second tenant’s user. It is blocked. The same sign-in works on your physical PC, because that traffic does not pass through your GSA.

To allow one partner, add that organization on the **Organizational settings** tab and customize its tenant restrictions. ([Microsoft guide](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-universal-tenant-restrictions))

## Exercise 5: Quick Access

Goal: reach the company network with no VPN and no inbound port.

### License the users

1. Start the Microsoft Entra Suite trial, or buy the add-ons. Look in the Microsoft 365 admin center under **Billing** > **Purchase services**, or in the Entra admin center’s license pages.
2. Note the trial’s end date and seat count on the confirmation screen, and turn off recurring billing.
3. Assign the license to Alice and Bob.

### Install the connector

1. On `SRVCORP01`, sign in to the Entra admin center as an Application Administrator.
2. Go to **Global Secure Access** > **Connect** > **Connectors** and select **Download connector service**.
3. Run the installer and sign in when prompted to register it. If the sign-in window does not appear, turn off IE Enhanced Security Configuration.
4. Back in **Connectors**, create a connector group named `CG-Corp` and add the server to it.

**Verify:** the connector shows green and active. On the server, both connector services are running:

```powershell
Get-Service | Where-Object DisplayName -like '*private network connector*'
```

### Publish the network

1. Go to **Applications** > **Quick Access**. Name it `Quick Access`, choose `CG-Corp` and save.
2. Select **Add Quick Access application segment**. Choose **IP address range (CIDR)**, `10.10.1.0/24`, ports `80,445,3389`, protocol TCP. Apply, then save.
3. Select **Edit application settings** > **Users and groups**, and assign `GSA-Lab-Users`.
4. Go to **Connect** > **Traffic forwarding**. Turn on the **Private access** profile and assign `GSA-Lab-Users`.
5. Wait about 15 minutes for the client to receive the change.

### Close the front door

Delete the setup rule, so the server accepts nothing from the internet:

```bash
az network nsg rule delete -g rg-gsa-lab --nsg-name SRVCORP01NSG -n setup-rdp
```

**Verify** on `CLIENT01`:

```powershell
Test-NetConnection 10.10.1.4 -Port 80      # True now
Test-NetConnection 10.10.1.4 -Port 3389    # True
Test-NetConnection 10.10.1.4 -Port 5985    # not published, no access
```

Then open `http://10.10.1.4` in Edge, map `\\10.10.1.4\Finance` as `SRVCORP01\labuser`, and RDP to `10.10.1.4` as `labadmin`. All three work, although the server has no inbound internet rule.

`Test-NetConnection` can report success once the *edge* accepts the connection. Always confirm with the real app too.

([Quick Access guide](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-quick-access))

## Exercise 6: Private DNS

Goal: use names instead of IP addresses.

1. Try `http://intranet.corp.lab` on `CLIENT01`. It fails, because your home DNS server has never heard of `corp.lab`.
2. In **Quick Access**, open the **Private DNS** tab. Enable private DNS and add the suffix `corp.lab`.
3. Wait about 15 minutes, then clear the cache with `ipconfig /flushdns`.

**Verify:**

```powershell
Get-DnsClientNrptPolicy | Where-Object Namespace -like '*corp.lab*'
Resolve-DnsName intranet.corp.lab
```

The first command shows the rule that GSA added to Windows. The second returns an address, which may be synthetic rather than `10.10.1.4`. The site and `\\files.corp.lab\Finance` should now open by name.

**Think about it:** who answered the query? Follow the path: client, edge, connector, Azure DNS inside `vnet-corp`.

## Exercise 7: Per-app access

Goal: give RDP to Alice only, with stronger rules, while Bob keeps the intranet.

1. Go to **Applications** > **Enterprise applications** > **New application**. Name it `PA-RDP-SRVCORP01` and choose `CG-Corp`.
2. Add an application segment: IP address `10.10.1.4`, port `3389`, TCP. Save.
3. Under **Users and groups**, assign **Alice only**.
4. Create a Conditional Access policy named `LAB - RDP needs fresh MFA`:
   - **Users:** `GSA-Lab-Users`, excluding `breakglass`.
   - **Target resources:** `PA-RDP-SRVCORP01`.
   - **Grant:** Require multifactor authentication.
   - **Session:** Sign-in frequency = Every time.
5. Wait about 15 minutes. In **Advanced diagnostics** > **Forwarding profile**, compare the priority of the new rule with the Quick Access rule for the same port.

**Verify:** sign out of Windows between users, because only one session at a time is supported.

| User | Intranet (80) | File share (445) | RDP (3389) |
| --- | --- | --- | --- |
| Alice | Works | Works | MFA prompt, then works |
| Bob | Works | Works | Blocked |

Bob is still assigned to Quick Access, whose range includes port 3389. He is blocked anyway, because the more specific app takes over the segment and he is not assigned to it. A VPN would normally have given both users the whole subnet.

**Finish properly:** remove `3389` from the Quick Access segment. Microsoft advises against leaving overlaps in place.

## Exercise 8: Web filtering and priority

Goal: build a company-wide baseline, then a stricter profile for one group, and see which one wins.

1. Go to **Connect** > **Traffic forwarding**. Turn on the **Internet access** profile and assign `GSA-Lab-Users`.
2. On `CLIENT01`, stop QUIC from bypassing the tunnel by running this in an elevated PowerShell:

```powershell
New-NetFirewallRule -DisplayName 'Block QUIC' -Direction Outbound `
  -Action Block -Protocol UDP -RemotePort 443
```

Microsoft’s pages differ here. The web filtering guide offers this rule, while the newer client guide prefers a cloud firewall block (preview). The local rule is simpler for a lab.

### Baseline for everyone

1. Go to **Secure** > **Web content filtering policies** > **Create policy**. Name it `WCF-Baseline-Block` with the action **Block**.
2. Add two rules: the web category **Gambling**, and the FQDN `neverssl.com,*.neverssl.com`.
3. Go to **Secure** > **Security profiles** > **Baseline profile** and link the policy.

### Profile for one group

1. Create the policy `WCF-Block-Reddit` with the action **Block** and the FQDN `reddit.com,*.reddit.com`.
2. Create the policy `WCF-Allow-Exception` with the action **Allow** and the FQDN `neverssl.com,*.neverssl.com`.
3. Create a security profile `SP-Lab-Users` with priority `200`. Link both policies, giving the exception the lower number.
4. Create a Conditional Access policy `LAB - Internet security profile`:
   - **Users:** Alice only.
   - **Target resources:** **All internet resources with Global Secure Access**.
   - **Session:** **Use Global Secure Access security profile** = `SP-Lab-Users`.
5. On Alice’s user page in Entra, select **Revoke sessions**, then sign in again on the client. Without this, a new profile can take 60 to 90 minutes to apply.

**Verify:** write down your prediction for each cell before you test it.

| Site | Alice | Bob |
| --- | --- | --- |
| Any gambling site | Blocked by baseline | Blocked by baseline |
| `http://neverssl.com` | Allowed by the exception | Blocked by baseline |
| `https://www.reddit.com` | Blocked by her profile | Allowed |

HTTP blocks show a plain text message. HTTPS blocks show “connection reset”, because the edge cannot insert a page into an encrypted session.

The `neverssl.com` row is worth testing carefully. Microsoft’s guide says evaluation stops at the first match in priority order, but also that block beats allow when policies conflict. The table assumes the first. Record what you actually see, along with the policy name in the traffic log. ([Web filtering guide](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering))

## Exercise 9: TLS inspection (optional)

Goal: let the edge read HTTPS, and see what changes for the user.

Anyone holding the root key below can impersonate any website to a machine that trusts it. Trust it on `CLIENT01` only, never on your own PC.

1. Go to **Secure** > **TLS inspection policies** > **TLS inspection settings** and select **+ Create certificate**. Use the name `gsalabtls` and the common name `GSA Lab TLS ICA`.
2. Select **Create CSR**. A `.csr` file downloads.
3. Upload it to Cloud Shell, rename it `gsalabtls.csr`, and sign it with a throwaway root:

```bash
cat > lab.cnf <<'EOF'
[req]
distinguished_name = dn
x509_extensions = v3_root
prompt = no
[dn]
CN = GSA Lab Root CA
O = GSA Lab
[v3_root]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
[v3_ica]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid
EOF

# 1. The root CA
openssl req -x509 -newkey rsa:4096 -sha256 -days 180 -nodes \
  -config lab.cnf -keyout rootCA.key -out rootCAchain.pem

# 2. Sign GSA's request as an intermediate CA
openssl x509 -req -in gsalabtls.csr -CA rootCAchain.pem \
  -CAkey rootCA.key -CAcreateserial -days 90 -sha256 \
  -extfile lab.cnf -extensions v3_ica -out signedcertificate.pem

# 3. Expect: signedcertificate.pem: OK
openssl verify -CAfile rootCAchain.pem signedcertificate.pem
```

4. Select **+ Upload certificate** and upload `signedcertificate.pem` and `rootCAchain.pem`.
5. In the **Actions** column, choose **Enable**. Wait for the status to change from Enrolling to **Active**.
6. On `CLIENT01`, trust the root from an elevated PowerShell:

```powershell
Import-Certificate -FilePath .\rootCAchain.pem `
  -CertStoreLocation Cert:\LocalMachine\Root
```

7. Create a TLS inspection policy named `TLS-Lab` with the action **Inspect**. Open it with **Edit** and read the two bypass rules Microsoft adds automatically.
8. Link `TLS-Lab` to `SP-Lab-Users`. Revoke Alice’s sessions and sign in again.

**Verify:** open `https://www.google.com` as Alice and view the certificate. The issuer is **Microsoft Global Secure Access Intermediate**. As Bob, it is still Google’s own.

**Go further:** create a web filtering policy that blocks the HTTP method `POST` for one site. You can now browse that site but not submit forms, which is impossible without inspection.

Microsoft-managed certificates (preview) remove the signing step. They are the better choice when you have no internal CA. ([TLS inspection tutorial](https://learn.microsoft.com/entra/global-secure-access/tutorial-internet-access-tls-inspection))

## Exercise 10: Logs and KQL

Goal: answer an investigator’s questions from the logs.

1. Create a Log Analytics workspace in `rg-gsa-lab`. Add Microsoft Sentinel if you want to practise detections. Both can incur charges, so check ingestion pricing first.
2. Go to **Entra ID** > **Monitoring & health** > **Diagnostic settings** > **Add diagnostic setting**.
3. Select `NetworkAccessTrafficLogs`, `SignInLogs` and `AuditLogs`, and send them to the workspace.
4. Repeat a few tests from earlier exercises and allow time for the logs to arrive.

What was blocked, for whom, and by which policy?

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(24h)
| where Action =~ "Block" or Action =~ "Denied"
| summarize Hits = count(), LastSeen = max(TimeGenerated)
    by UserPrincipalName, DestinationFqdn, PolicyName
| order by Hits desc
```

Who reached the private server, on which port, from which process?

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(24h)
| where TrafficType =~ "Private"
| summarize Connections = count()
    by UserPrincipalName, InitiatingProcessName,
       DestinationFqdn, DestinationIp, DestinationPort
| order by Connections desc
```

Is any user touching an unusual number of private destinations? This is a simple lateral movement check.

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(7d)
| where TrafficType =~ "Private"
| summarize Targets = dcount(strcat(DestinationIp, ":", DestinationPort))
    by UserPrincipalName, bin(TimeGenerated, 1h)
| where Targets > 10
```

The column names and values are from general knowledge of this table, not checked against its current schema. If a query errors or returns nothing, run `NetworkAccessTraffic | take 10` and adjust.

**Produce some data for the last query:** as Alice, run `80,443,445,3389,5985 | ForEach-Object { Test-NetConnection 10.10.1.4 -Port $_ }`. Which attempts appear in the log, and which never entered the tunnel?

## Exercise 11: Universal CAE

Goal: cut off an active user without waiting for the token to expire.

1. As Alice on `CLIENT01`, open the intranet page and keep the client connected. Confirm its version is 1.8.239.0 or later.
2. As admin, open Alice’s user page and select **Revoke sessions**.
3. Start a timer. Within about 2 to 5 minutes, the client asks Alice to sign in again.
4. Ignore the prompt. After 2 minutes the tunnels drop and the intranet stops loading.
5. Sign in again and confirm access returns.
6. Repeat with **Block sign in** on her account. This time she cannot recover. Unblock her afterwards.

**Verify:** record the time from your click to loss of access. Without CAE, it could have been up to 90 minutes.

## Exercise 12: Clean up

Order matters. If you turn off signaling while a compliant network policy is on, you can block your own users.

1. Delete the `LAB -` Conditional Access policies.
2. Turn off Universal Tenant Restrictions, and revert the default tenant restrictions policy.
3. Turn off Conditional Access signaling.
4. Unlink the policies from the baseline profile, then delete the security profiles and filtering policies.
5. Turn off all three forwarding profiles.
6. Delete `PA-RDP-SRVCORP01` and the Quick Access app, then the connector group.
7. Uninstall the client. Remove the lab root certificate from `CLIENT01` and delete `rootCA.key` from Cloud Shell.
8. Delete the diagnostic setting.
9. Delete the Azure resources:

```bash
az group delete -n rg-gsa-lab --yes
```

10. Confirm that recurring billing is off for the trial.

Between lab sessions, stop paying for compute with `az vm deallocate -g rg-gsa-lab -n SRVCORP01`. Disk and public IP charges continue.

## Troubleshooting

Start with **Advanced diagnostics** > **Health check**, then **Policy tester**. Together they tell you whether the client is broken or the rule is missing.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Client connected, but a site is not tunneled | Secure DNS is on, so the client cannot match names | Turn off DNS over HTTPS in the browser |
| Some sites skip filtering | IPv6 or QUIC traffic | Prefer IPv4 and block UDP 443 |
| Private app works by IP but not by name | Suffix missing, or Group Policy NRPT rules override the client’s | Check `Get-DnsClientNrptPolicy` |
| Private IP unreachable at home | Your home subnet overlaps the company range | Use a different range. Tunneling fails for the local subnet |
| User blocked after a segment moved to its own app | Assignments do not carry over | Assign the user to the new app |
| User in a group, but not covered | Nested group | Assign the group directly |
| Only Private works on a personal device | The device is Entra registered | Join it to Entra ID |
| New security profile has no effect | Token has no profile ID yet | Revoke sessions, or wait up to 90 minutes |
| Everyone suddenly blocked | Signaling turned off while the policy is on | Sign in as `breakglass` and disable the policy |
| Connector inactive | Outbound 443 blocked, or its traffic is inspected | Allow the Microsoft URLs without inspection |

([Known limitations](https://learn.microsoft.com/en-us/entra/global-secure-access/reference-current-known-limitations))

## Check your understanding

Answer these aloud, as if a client had asked. The answers follow.

1. A client owns Microsoft 365 E3. What can they do with GSA today, at no extra cost?
2. What is the difference between a forwarding profile and a security profile?
3. A branch office has no GSA clients. Can its staff use Private Access?
4. Why can the edge block `reddit.com` without TLS inspection, but not one subreddit?
5. Why does the connector need no inbound firewall rule?
6. An attacker steals a user’s password and session token. Which GSA feature stops them, and what does it cost?

### Answers

1. Protect Microsoft traffic: compliant network check, universal tenant restrictions, source IP restoration and enriched logs. E3 includes P1.
2. A forwarding profile decides which traffic enters GSA. A security profile decides what is allowed once it is there.
3. No. Remote networks carry Microsoft and internet traffic only. Private Access needs the client.
4. The host name is visible in the TLS handshake. The path is encrypted.
5. It opens outbound connections to the edge, and user traffic returns through them.
6. The compliant network check, included in P1. The token fails outside your GSA network.

## Sources

Checked 22 December 2026. Each section links the Microsoft page it relies on. These supplied the remaining facts:

- [What is Global Secure Access?](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access): components and the licensing table
- [Private and Internet Access in one offering](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/global-secure-access-private-access-and-internet-access-in-one-offering/4569098): the November 2026 license
- [SAMexpert Entra licensing guide](https://samexpert.com/entra-id-licensing-guide/): list prices and plans that include P1, read from the search summary only
