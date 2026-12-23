# TechCorp Active Directory Home Lab

**Portfolio project | Windows administration, networking, identity and access management**

## Overview

I built an isolated enterprise-style Windows environment on a 16 GB laptop running Proxmox VE. The fictitious company, TechCorp, has five departments and 100 simulated employee accounts. The lab demonstrates the day-to-day responsibilities of IT support, systems administration, and identity and access management: deploying a domain, joining a workstation, assigning permissions, enforcing policies, and troubleshooting account and network issues.

## Architecture

```mermaid
flowchart TD
    A[Physical laptop - Proxmox VE] --> B[vmbr0 - Home LAN / host management]
    A --> C["vmbr1 - Isolated lab LAN<br/>192.168.50.0/24"]
    C --> D["DC01 - Windows Server 2025<br/>192.168.50.10 static"]
    C --> E["PC01 - Windows 11 Enterprise<br/>192.168.50.100 DHCP lease observed"]
    D --- F[AD DS / DNS / DHCP / Group Policy / SMB]
```

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE on a 16 GB RAM laptop |
| Lab network | `vmbr1`, isolated `192.168.50.0/24` network; no default gateway |
| Active Directory forest and domain | `corp.example.test` |
| NetBIOS domain | `TECHCORP` |
| Domain controller | DC01, Windows Server 2025 Standard Evaluation, static `192.168.50.10` |
| Client | PC01, Windows 11 Enterprise Evaluation; VirtIO network and storage, QEMU guest tools |
| DHCP | TechCorp-LAN, `192.168.50.100–192.168.50.199`; DNS `192.168.50.10` |
| DNS | AD-integrated domain name resolution |
| File share | `\\dc01.corp.example.test\HR` |

## Identity and access design

```text
corp.example.test
└── TechCorp
    ├── Departments
    │   ├── Finance
    │   ├── HR
    │   ├── IT
    │   ├── Operations
    │   └── Sales
    ├── Disabled Accounts
    ├── Security Groups
    ├── Service Accounts
    └── Workstations
        └── PC01
```

Departmental groups: `SG_Finance`, `SG_HR`, `SG_IT`, `SG_Operations`, and `SG_Sales`. The lab provisions 100 fictitious employee identities across the five departments. HR01 and IT01 are standard domain users used to validate access separation; they are not domain administrators.

## Implementation

1. Installed Proxmox VE and configured the host management network and an isolated internal virtual switch.
2. Installed Windows Server 2025 with AD DS, DNS, and DHCP, then promoted DC01 to the domain controller for `corp.example.test`.
3. Created departmental organizational units (OUs), security groups, and simulated accounts.
4. Installed Windows 11 Enterprise, VirtIO drivers, and guest tools; verified IP assignment and joined PC01 to the domain.
5. Defined a user Group Policy Object (GPO), `HR-Restrict-ControlPanel`, linked to the HR OU. It blocks Control Panel and Windows Settings for HR users, without applying that restriction to IT users.
6. Created an HR SMB share with share-level and NTFS access controls. HR group members have modify access; administrative accounts retain full control. Ordinary users outside HR are not granted access.
7. Practiced password resets, user account disable/enable operations, and domain authentication verification.

## Validation and test results

The following outcomes are based on my interactive lab tests. Selected results are documented in the screenshots below. Password-reset and account disable/enable tests were completed during the lab but are not pictured.

| Test | Result |
| --- | --- |
| DHCP lease on PC01 | Passed — received `192.168.50.100` with the domain DNS suffix |
| DNS resolution of DC01 and AD service records | Passed |
| PC01 domain join and placement in Workstations OU | Passed |
| HR01 and IT01 domain logins | Passed |
| HR policy applied to HR01; Control Panel restricted | Passed |
| IT01 is in SG_IT and HR GPO is not applied | Passed |
| HR01 creates a file in the HR share | Passed |
| IT01 is denied access to the HR share | Passed |
| IT01 can open Control Panel | Passed |
| Disabled HR01 cannot authenticate online; re-enabled HR01 can log in | Passed |

## Troubleshooting and support cases

| Issue | Diagnostic and resolution |
| --- | --- |
| Domain controller promotion failed | Prerequisite validation identified a DSRM password complexity issue. Retried with a compliant password and verified DNS afterward. |
| Workstation initially did not obtain a DHCP IP | Checked DHCP and DNS service state, scope activation, interface binding, and DHCP authorization; renewed the client lease and verified successful IP assignment. |
| Domain join returned access denied | Reviewed the domain join error and client NetSetup log; retried from elevated Windows PowerShell with the appropriate domain credentials. |
| Active Directory/Group Policy commands were not recognized | Distinguished between the client and administration server; executed the management cmdlets on DC01 and installed the Group Policy Management feature. |
| Employee forgot password | Reset the test account password using an interactive secure prompt and confirmed authentication. |
| Account offboarding and restoration | Disabled a test account, confirmed blocked authentication, re-enabled it, and verified restored access. |

## Administration commands

### DC01 — Read-only checks

```powershell
Get-ADDomain
Get-ADComputer PC01 | Select-Object Name, DistinguishedName
(Get-ADUser -Filter * -SearchBase 'OU=Departments,OU=TechCorp,DC=corp,DC=example,DC=test').Count
Get-Service DNS,DHCPServer
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.50.0
Get-GPO -Name 'HR-Restrict-ControlPanel'
Get-SmbShareAccess -Name HR
icacls C:\TechCorpShares\HR
Search-ADAccount -LockedOut -UsersOnly
```

### DC01 — Account management (lab test identities only)

```powershell
Set-ADAccountPassword -Identity 'hr01' -Reset -NewPassword (Read-Host 'New password' -AsSecureString)
Disable-ADAccount -Identity 'hr01'
Get-ADUser hr01 | Select-Object SamAccountName,Enabled
Enable-ADAccount -Identity 'hr01'
```

### PC01 — Workstation validation

Run identity and user policy checks as the standard test employee, without elevation:

```powershell
whoami
ipconfig /all
nslookup dc01.corp.example.test
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
gpupdate /force
gpresult /r /scope user
control.exe
```

## Screenshot evidence

Screenshots are from the actual lab. They have been cropped for readability, and home-network addresses and device identifiers have been masked for privacy. The validation results remain visible.

### Infrastructure and network

**Proxmox VM inventory — DC01 and PC01 running on pve01.**

![Proxmox VM inventory — DC01 and PC01 running on pve01.](screenshots/01-proxmox-vm-inventory.png)

**Proxmox networking — vmbr1 is the isolated lab bridge, separate from host management on vmbr0.**

![Proxmox networking — vmbr1 is the isolated lab bridge, separate from host management on vmbr0.](screenshots/02-isolated-network-bridge.png)

### Identity and directory services

**Active Directory Users and Computers — corp.example.test domain console (tree collapsed; OU hierarchy is documented above).**

![Active Directory Users and Computers — corp.example.test domain console (tree collapsed; OU hierarchy is documented above).](screenshots/03-active-directory-domain.png)

**PowerShell confirms 100 simulated accounts and five departmental security groups.**

![PowerShell confirms 100 simulated accounts and five departmental security groups.](screenshots/04-employee-count-and-security-groups.png)

### DHCP and workstation configuration

**Active DHCP scope and PC01 lease at 192.168.50.100.**

![Active DHCP scope and PC01 lease at 192.168.50.100.](screenshots/05-dhcp-scope-and-lease.png)

**PC01 receives its IPv4 address and DNS server from DC01; the isolated LAN has no default gateway.**

![PC01 receives its IPv4 address and DNS server from DC01; the isolated LAN has no default gateway.](screenshots/06-pc01-ip-configuration.png)

### Group Policy targeting

**HR user policy results show HR-Restrict-ControlPanel applied and SG_HR membership.**

![HR user policy results show HR-Restrict-ControlPanel applied and SG_HR membership.](screenshots/07-hr-group-policy-applied.png)

**IT user policy results show SG_IT membership without the HR restriction.**

![IT user policy results show SG_IT membership without the HR restriction.](screenshots/08-it-group-policy-not-applied.png)

### File permissions and access validation

**SMB permissions grant Domain Admins Full and SG_HR Change; NTFS permissions grant SG_HR Modify.**

![SMB permissions grant Domain Admins Full and SG_HR Change; NTFS permissions grant SG_HR Modify.](screenshots/09-smb-and-ntfs-permissions.png)

**HR user successfully creates a test document in the HR network share.**

![HR user successfully creates a test document in the HR network share.](screenshots/10-hr-shared-folder-access.png)

**IT01 is authenticated to TECHCORP, PC01 is domain-joined, and the HR share returns Access is denied.**

![IT01 is authenticated to TECHCORP, PC01 is domain-joined, and the HR share returns Access is denied.](screenshots/11-it-access-denied-and-domain-membership.png)

## Security and design limitations

- The internal virtual network is isolated from the home LAN. Keep the domain controller and its DHCP server on `vmbr1`; do not bridge the lab DHCP server onto the home network.
- The file share resides on DC01 to conserve hardware resources. A production architecture should use a separate member file server, multiple domain controllers where appropriate, secured management access, tested backups, and monitoring.
- The HR restriction is a demonstration of user policy targeting, not a substitute for least-privilege permissions or endpoint security.
- This project uses evaluation Windows editions. Verify their activation and evaluation expiration before relying on the lab long-term. No production availability or enterprise-scale performance is claimed.

## Skills demonstrated

Windows Server • Active Directory Domain Services • DNS • DHCP • Group Policy • PowerShell • Proxmox VE • Virtual networking • Windows 11 • Identity and access management • SMB • NTFS • Role-based access control • Troubleshooting • Account lifecycle management
