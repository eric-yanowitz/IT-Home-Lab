# DHCP Configuration

## Objective
Install and set up DHCP server on `NYC-DC01`.

## DHCP Server
Install DHCP server in Server Manager through **Manage** > **Add Roles and Features** > select **DHCP Server** > click **Add Features** > continue with default settings to installation. 

## DHCP Authorization
Authorize DHCP in Active Directory by clicking flag > **Complete DHCP configuration** > **Commit** with current credentials.

## DHCP Configuration
Create DHCP scope through **Tools** > **DHCP** > select `NYC-DC01.servicedesk.lab` > click **IPv4** > **Action** > **New Scope...**. Name it `Servicedesk-Clients` and give it a description. Set the IP address range (`192.168.10.100-192.168.10.200`) and subnet mask (`255.255.255.0`). Leave address exclusions blank, offer delay at default (0 milliseconds), and lease duration at default (8 days). Select yes for configuration options. Add `192.168.10.1` for the router/default gateway. Enter `servicedesk.lab` for the DNS suffix and `192.168.10.10` for the DNS server IP address. Skip WINS Servers options. Activate the scope. 

## Configuration Decisions
Authorize the DHCP server in Active Directory to allow it to issue leases. Configure a pool of 101 IP addresses to accommodate client workstations and allow for future expansion. Leave address exclusions blank because the static IP addresses of infrastructure devices fall outside the DHCP address pool. Configure the default gateway, DNS suffix, and DNS server IP address through DHCP to avoid manually configuring these settings on each client workstation. Skip WINS configuration because the network uses DNS for name resolution.

## Verification
Confirm DHCP is installed and running. Verify DHCP server is authorized in Active Directory. Confirm scope is active and IP address range is correct. Verify lease duration, router, DNS domain name, and DNS server options have the correct values.

<img src="01-dhcp-configuration.png" alt="DHCP Configuration" width="900">