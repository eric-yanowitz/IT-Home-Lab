# Organizational Units

## Objective
Create organizational units (OUs) for company departments, workstations, and disabled users. Move `WIN11-01` to `Workstations` OU.

## Organizational Unit Creation
Create organizational units through **Server Manager** > **Tools** > **Active Directory Users and Computers** > right-click `servicedesk.lab` > **New** > **Organizational Unit**. Create OUs for `Sales`, `HR`, `IT`, `Workstations`, and `Disabled Users`.

## Workstation Placement
Move `WIN11-01` to `Workstations` in **Active Directory Users and Computers** through **Computers** > right-click `WIN11-01` > **Move** > `Workstations` > **OK**.

## Configuration Decisions
Create organizational units for company departments to logically organize users and simplify user management. Create separate OU for workstations because users are not tied to a single workstation and computer accounts may require different Group Policies. Create OU for disabled users to simplify account management during employee offboarding.

## Verification
Verify organizational units are created under `servicedesk.lab` with `Get-ADOrganizationalUnit -Filter * | Format-Table Name, DistinguishedName`.

Verify `WIN11-01` is in `Workstations` OU with `Get-ADComputer WIN11-01 | Select-Object Name, DistinguishedName`.

<img src="01-organizational-units.png" width="900">