# Initial Server Setup

## Objective
Configure server `NYC-DC01` with static IP address in preparation for its deployment as a domain controller.

## Network Configuration
Check current IP configuration of `NYC-DC01` with `ipconfig /all` -> server has an APIPA address `169.254.129.114`. Set up static IP address for server and DNS, and set both to `192.168.10.10`.

## Configuration Procedure
**Start** > **Run** > `ncpa.cpl` OR **Control Panel** > **Network and Internet** > **Network and Sharing Center** > **Change Adapter Settings**.

Select **Ethernet** adapter and go to **Properties**. From **Properties** select **IPv4** and in **General** tab set static IP by selecting '**Use the following IP address:**'. Set IP address, subnet mask, and default gateway, as well as DNS server IP address below.

## Configuration Decisions
Change server to static IP for addressing consistency and to avoid dependencies on a DHCP server. IP addresses for server and preferred DNS server are set to the same value because DNS will be hosted on the same machine.

## Verification
Verify changes with `ipconfig /all`: DHCP is disabled, IPv4 address is correct and no longer an APIPA address, and subnet mask, preferred DNS server address, and default gateway are correct.

<img src="01-static-ip-configuration.png" alt="Static IP Configuration" width="900">