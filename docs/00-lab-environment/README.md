# Lab Environment

## Objective
Create client and server VMs using VirtualBox with Windows 11 Enterprise and Windows Server 2022 operating systems. Configure a NAT Network to connect both VMs to the same private virtual network. Take screenshots, baseline snapshots, and document procedures.

## Virtual Machines
Set up the client VM named `WIN11-01` and the server named `NYC-DC01`. Specify hardware for both as 4 GB RAM, 2 vCPUs, and an 80 GB dynamically allocated virtual disk. Install Windows 11 Enterprise on `WIN11-01` and Windows Server 2022 on `NYC-DC01`.

## Network Configuration
Configure a **NAT Network** named `ServicedeskLab` - disable VirtualBox's built-in DHCP service and set **Network CIDR** to `192.168.10.0/24`. Connect both VMs to `ServicedeskLab` using **Adapter 1** for each with virtual cable connected.

## Configuration Decisions
Change network from NAT to NAT Network to allow VMs to share a private network. Disable VirtualBox's DHCP to allow `NYC-DC01` to be configured as the DHCP server (without DHCP conflicts) and assigned a static IP. Configuring it with a static IP simulates a corporate environment where infrastructure servers are given static IPs for consistent addressing and service availability by avoiding dependencies on DHCP servers in case of outages.

## Verification
Verify client and server setup with `hostname` (computer name), `whoami` (user identity), and `winver` (Windows edition and version details).

## Snapshots
Take baseline snapshots of both VMs to provide a rollback point before implementing Active Directory.

<img src="01-windows11-workstation.png" alt="Windows 11 Workstation" width="900">

<img src="02-windows-server.png" alt="Windows Server 2022" width="900">

<img src="03-nat-network.png" alt="NAT Network Configuration" width="900">

<img src="04-virtual-machines.png" alt="Virtual Machines" width="900">