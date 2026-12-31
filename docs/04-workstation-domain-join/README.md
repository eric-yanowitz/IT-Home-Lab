# Workstation Domain Join

## Objective
Verify DHCP lease and DNS resolution on `WIN11-01`. Create a standard domain test user. Join `WIN11-01` workstation to the domain `servicedesk.lab`. Test domain authentication on `WIN11-01` with the test user and verify domain membership. Take snapshots of both VMs before moving on to Group Policy.

## Client DHCP and DNS Verification
Verify IP address and DNS server address are obtained automatically on `WIN11-01` through **Control Panel** > **Network and Internet** > **Network and Sharing Center** > **Change Adapter Settings** > select **Ethernet** adapter > **Properties** > select **IPv4** > **Properties** > **General** tab. Confirm **Obtain an IP address automatically** and **Obtain DNS server address automatically** are selected.

Verify DHCP lease is active with `ipconfig /all`. Confirm IPv4 address falls within DHCP address pool (`192.168.10.100-192.168.10.200`) and `192.168.10.10` is listed for both DHCP Server and DNS Servers.

Verify hostname resolution with `nslookup NYC-DC01.servicedesk.lab` and domain controller discovery with `nslookup -type=SRV _ldap._tcp.dc._msdcs.servicedesk.lab`.

Verify DHCP lease is active on `NYC-DC01` through **Server Manager** > **Tools** > **DHCP** > select `NYC-DC01.servicedesk.lab` > **IPv4** > **Scope** > **Address Leases**. Confirm `WIN11-01` appears with its corresponding lease details.

## Domain User Creation
Create a standard domain user to test domain authentication from `WIN11-01` through **Server Manager** > **Tools** > **Active Directory Users and Computers** > select `servicedesk.lab` > right-click **Users** > **New** > **User**. Enter full name `Lab Test`, logon name `lab.test`, and temporary password. Leave **User must change password at next logon** checked.

## Domain Join Procedure
Join `WIN11-01` to `servicedesk.lab` domain through **Control Panel** > **System and Security** > **System** > **Domain or Workgroup** (related links section) > **Computer Name** tab > **Change...** > select **Domain** and enter `servicedesk.lab`. Enter domain administrator credentials (`SERVICEDESK\Administrator` and its password) when prompted.

Restart workstation to apply changes.

## Domain User Authentication
After restart, test domain authentication at login screen by selecting **Other user** > enter `SERVICEDESK\lab.test` and temporary password > change temporary password when prompted > allow Windows to create new user profile.

## Configuration Decisions
Create a standard domain user to simulate a corporate environment where employees sign in to client workstations using standard domain accounts. Leave **User must change password at next logon** enabled to simulate employee onboarding where users replace their administrator-assigned temporary passwords with their own passwords upon first logon.

## Verification
Verify workstation identity with `hostname` and domain user identity with `whoami`. Confirm signed-in user is `servicedesk\lab.test`. Verify `NYC-DC01` is the logon server with `$env:LOGONSERVER`.

Confirm `WIN11-01` is a member of `servicedesk.lab` with `Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain`.

On `NYC-DC01`, verify that the `WIN11-01` computer object exists in Active Directory and is enabled with `Get-ADComputer -Identity WIN11-01`.

## Snapshots
Take snapshots of both VMs to provide a rollback point before working on Group Policy.

<img src="01-client-ip-configuration.png" alt="Client IP Configuration" width="900">

<img src="02-client-dns-resolution.png" alt="Client DNS Resolution" width="900">

<img src="03-dhcp-address-lease.png" alt="DHCP Address Lease" width="900">

<img src="04-domain-join-verification.png" alt="Domain Join Verification" width="900">