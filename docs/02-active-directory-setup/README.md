# Active Directory Setup

## Objective
Install Active Directory Domain Services (AD DS) and DNS service on `NYC-DC01`, and promote `NYC-DC01` to domain controller. Then verify services are installed and running, and configurations of domain, domain controller, and DNS are correct.

## Active Directory Domain Services
Install Active Directory Domain Services in Server Manager through **Manage** > **Add Roles and Features** > select **Role-based or feature-based installation** > select `NYC-DC01` as destination server > select **Active Directory Domain Services** > continue with default settings to installation.

## Domain Controller and DNS
After installing AD DS, promote `NYC-DC01` to domain controller by clicking flag next to **Manage** > **Promote this server to a domain controller**. In the installation wizard add **new forest** with root name `servicedesk.lab`, set up Directory Services Restore Mode (DSRM) recovery password, and install **DNS server** and enable **Global Catalog** when given the option.

## Configuration Decisions
Add a new forest because no AD infrastructure is set up yet and an AD domain must belong to a forest. Install DNS alongside AD DS because the client will need a DNS server to locate the domain controller. Ignore the DNS delegation warning because there is no existing parent DNS zone in the infrastructure.

## Verification
Confirm both services are installed and running, domain and forest names match `servicedesk.lab`, `NYC-DC01` is configured as a Global Catalog server at `192.168.10.10`, and `servicedesk.lab` exists as a primary DNS zone.

<img src="NYC-DC01-ad-verification.png" alt="Active Directory Verification" width="900">

<img src="NYC-DC01-dns-zones.png" alt="DNS Server Zones" width="900">