# When the River Took Out the Internet: Redesigning for Resilience After the 2019 Arkansas River Flood

**Role:** Director of IT, a regional company headquartered in Stuttgart, Arkansas
**When:** 2019 and the years that followed
**Scope:** Offsite colocation, hybrid identity, Exchange to Microsoft 365 migration, two-way backup and replication, ISP and switch redundancy, outage communications
**Environment:** 35 home office staff, 40 consultants, 12 contractors, and 250+ employees at 13 retail locations

> **Summary:** In 2019 the Arkansas River flood took out our only internet provider  for four to five days and the local cell network for nearly two. Email and the web application our field consultants depended on were both down, because everything ran in one building behind one connection. I redesigned the infrastructure so that losing the home office would no longer take email and our main application down with it. The next time the home office lost its internet connection, email kept working.

---

## The problem

Our home office in Stuttgart, Arkansas ran everything on premises: Exchange email, Active Directory, file and ERP servers, and the main web application that our consultants and contractors used every day. Stuttgart had very few internet options, so we depended on a single provider, Suddenlink.

During the 2019 Arkansas River flood, Suddenlink lost the cable that runs under the river, as they explained it to us. That cut internet service for the eastern part of the state.

- **Internet was down for four to five days.**
- **Cell service was down for about a day and a half to two days.**
- Nobody could send or receive email, inside or outside the company.
- 40 consultants and 12 contractors could not use the web application they depended on.
- Our 13 retail locations kept running, but could not reach the home office.

Everything that mattered lived in one building behind one connection. That was a single point of failure, and I should have addressed it before the flood exposed it.

## What I did

### 1. Kept people informed during the outage

With internet and cell both out, I had a member of my IT staff drive out of the area until they found a signal, then start contacting consultants, contractors, and our retail locations to tell them what was going on. When cell service came back, the signal was weak but enough to send and receive email from phones, and we used that until the internet was restored.

A large part of my job that week was simply being the person people could bring their frustration to. Users and management were frustrated, and they had a right to be.

### 2. Moved critical services out of the building

Once we were through it, I set up a **colocation site in Little Rock** and moved the two services the business could least afford to lose:

- **Exchange Server**, so email kept working if Stuttgart was cut off.
- **Our main web application**, so consultants and contractors could keep working from the field.

The colo connected back to Stuttgart over a **site-to-site IPsec VPN**.

### 3. Adopted hybrid identity and moved email to Microsoft 365

- Synced our on-premises Active Directory to **Azure AD** with **Azure AD Connect**, so one set of credentials worked on premises and in the cloud. Azure AD was the identity layer for cloud services, with domain controllers in **Little Rock** and **Stuttgart** behind it.
- Migrated **Exchange from the colo to Microsoft 365**, then led the move to **Office 365** for home office staff, contractors, and consultants.

### 4. Backed up and replicated across sites with Veeam

I used **Veeam Backup & Replication** to back up and replicate in **both directions** over the VPN: the virtual machines in Stuttgart to Little Rock, and the Exchange server at the colo back to Stuttgart. I scheduled the jobs so they finished overnight without competing with daytime traffic on the link. Losing either building would no longer mean losing its servers or its data.

### 5. Added a second internet provider

As soon as a second provider became available in Stuttgart, I added one. Two connections that follow the same physical path can be cut by the same flood, so the route mattered as much as the second contract.

### 6. Mapped the network and made the switches redundant

After the second ISP was in, I turned to the network inside the building. Redundant internet doesn't help much if one switch or one cable can still cut people off. We were in a very old building, and tracing the cabling was difficult, so I brought in outside help. Together we mapped every switch and set up redundancy between them, and for the first time we had an accurate picture of how the home office network was put together.

## Architecture

**Before the flood:** everything in one building, behind one connection.

```mermaid
flowchart LR
    Field["Consultants, contractors,<br/>retail locations"] -->|Internet| ISP1["Single ISP<br/>(cable under the river)"]
    ISP1 --> HQ
    subgraph HQ["Stuttgart home office"]
        AD1["Active Directory"]
        EX1["Exchange Server"]
        WEB1["Main web application"]
        FS1["File and ERP servers"]
    end
```

**After the redesign:** losing the home office no longer takes down email or the main application.

```mermaid
flowchart TB
    Users["Consultants, contractors,<br/>retail locations, management on phones"]

    subgraph Cloud["Microsoft cloud"]
        M365["Microsoft 365 / Office 365<br/>(email)"]
        AAD["Azure AD"]
    end

    subgraph LRC["Little Rock colocation"]
        WEB["Main web application"]
        DCLR["Domain controller"]
    end

    subgraph STG["Stuttgart home office"]
        DCST["Domain controller"]
        VMS["File and ERP servers (VMs)"]
        VBR["Veeam backup server"]
        SW["Mapped, redundant switches"]
    end

    ISPA["ISP A"] --> STG
    ISPB["ISP B<br/>(added when available)"] --> STG

    Users --> M365
    Users --> WEB
    AAD --- M365
    DCST -. "Azure AD Connect sync" .-> AAD
    DCLR <-- "AD replication" --> DCST
    STG <== "Site-to-site IPsec VPN<br/>Veeam backup and replication (both directions)" ==> LRC
```

## Outcome

- **The new design was tested by a real outage.** Before the second ISP was in place, the home office lost its internet connection again. This time Exchange, running at the Little Rock colo, kept working, and management kept getting email on their phones.
- **Email and the main web application no longer depended on the home office.** 40 consultants and 12 contractors could keep working through a Stuttgart outage.
- **Each site's critical servers were backed up to the other**, so losing one building did not mean losing its data.
- **Everyone moved to Office 365 on one identity**, including contractors and consultants.
- **A second ISP** removed the single connection that had taken us down.
- **A fully mapped, redundant switch network** at the home office, so one failed switch or cable no longer cut people off.

## What I learned

- **Plan for losing the building, not just a server.** We had backups. What we didn't have was anywhere else to run.
- **Fix single points of failure before they fail.** The business didn't know that everything depended on one cable. It was my job to know, and to make the case for fixing it before a flood did it for me.
- **"Redundant" has to mean physically separate.** A second circuit along the same route is not a second path.
- **Have a communications plan that doesn't depend on your own systems.** Ours turned out to be a person in a car. Now I'd write down who contacts whom, and how, ahead of time.
- **Ask your provider for specifics, and verify them.** I took the ISP's explanation at face value. I've since learned to ask for details and check them.

## How I would do it today

Most of the design still holds up. Here is what I'd add with today's tools, mapped loosely to the **NIST Cybersecurity Framework 2.0** functions.

| Area | What I would do now | NIST CSF 2.0 |
|---|---|---|
| Business continuity plan | Write and test a BC/DR plan with recovery time and recovery point targets for each system, plus an out-of-band contact tree (personal phones, a text alert service). Run a tabletop exercise each year. | Govern, Recover |
| Identity | Use **Microsoft Entra ID** (Azure AD's new name) with **MFA for everyone**, **Conditional Access** (block legacy sign-in, require compliant devices for admins), and separate admin accounts. Use password hash sync so cloud sign-in keeps working even if every on-premises server is down. | Protect |
| Contractors and consultants | Use Entra **B2B guest accounts** with access reviews and automatic expiration instead of full internal accounts. | Protect, Govern |
| Backups | Follow **3-2-1-1-0**: three copies, two kinds of media, one offsite, one **immutable or air-gapped** copy that ransomware can't encrypt or delete, and zero errors on restore tests. Back up Microsoft 365 too, since Microsoft's retention isn't a backup. | Protect, Recover |
| Web application | Host it in Azure App Service or behind Azure Front Door with a web application firewall instead of on colocated hardware. | Protect |
| Infrastructure as code | Define the Azure resources in **Bicep or Terraform** so the environment can be rebuilt from source control in another region. | Identify, Recover |
| Network | Use SD-WAN or firewall failover across both ISPs, plus a **cellular or satellite backup link** that doesn't share the local cable path at all. | Protect, Recover |
| Monitoring | Send sign-in, firewall, and server logs to **Microsoft Sentinel** or another SIEM, with alerts for unusual sign-ins and failed backups. Run Defender for Endpoint on servers and laptops. Add external uptime monitoring so IT knows about an outage before users call. | Detect, Respond |
| Asset inventory | Keep a current list of systems, owners, and which ones are business critical, so recovery happens in the right order. | Identify |

---

*Written from memory about work I led. Company details are kept general, and no confidential data is included.*
