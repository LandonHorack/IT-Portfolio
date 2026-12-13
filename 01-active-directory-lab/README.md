# Active Directory Domain Services Lab

Built a Windows Server 2025 domain controller from scratch in VirtualBox, then created an organization structure, users, groups, delegated permissions, and Group Policy for a fictional company (`landumps.com`).

> **Status:** Parts 1 to 9 are complete and documented below. Joining a Windows 11 client to the domain (Part 10) is in progress. See [Remaining work](#remaining-work).

## Summary

- Deployed a Windows Server 2025 virtual machine in VirtualBox on a 16 GB host and promoted it to a domain controller for a new forest with integrated DNS
- Designed a static IP plan and an isolated NAT Network so a server and client can communicate without exposing the lab to a home network
- Built an OU structure (HR, Finance, Graphic Design, IT Helpdesk, Admin Accounts) with separate Users and Computers OUs, plus users and security groups per department
- Reset passwords, forced password changes at next logon, and used the Delegation of Control Wizard to hand OU-level permissions to a security group
- Created a Group Policy Object and linked it to the Finance Users OU
- Verified domain health by inspecting DNS records and running `dcdiag`

## Environment

| Item | Value |
|---|---|
| Host | Intel Core i5-11400H, 16 GB DDR4, 600 GB free disk |
| Hypervisor | VirtualBox 7.2.22 |
| Server OS | Windows Server 2025 Standard (Evaluation), Desktop Experience |
| Client OS | Windows 11 (CLIENT01, in progress) |
| Domain | `landumps.com` (NetBIOS name `LANDUMPS`) |

| Machine | Role | RAM | vCPUs | Address |
|---|---|---|---|---|
| DC01 | Domain controller, DNS | 2 GB | 2 | 10.0.2.10 (static) |
| CLIENT01 | Domain-joined workstation | 4 GB | 2 | DHCP from ADLAB |

Both machines sit on a VirtualBox NAT Network named `ADLAB` (10.0.2.0/24, gateway 10.0.2.1).

## Part 2: Virtual machine and network design

I created DC01 with 2 GB of RAM, 2 vCPUs, and a dynamically allocated 50 GB disk, which keeps the lab light enough to run beside my normal PC.

For networking I chose a **NAT Network**. Plain NAT gives each VM its own isolated network, so the server and client could not see each other. Internal Network lets them talk but has no internet. Bridged would put a DNS server on my home network and risk conflicts with my router. A NAT Network lets the VMs reach each other and the internet while staying separate from my home network.

![DC01 VM settings](images/01-dc01-vm-settings.png)

*Initial DC01 settings. The adapter here still shows plain NAT; I later moved it to the `ADLAB` NAT Network (see the troubleshooting log).*

## Part 3: Installing Windows Server

I installed **Windows Server 2025 Standard (Desktop Experience)**.

- **Standard vs. Datacenter:** the main difference is virtualization rights. Datacenter allows unlimited virtual machines per license, while Standard is limited.
- **Desktop Experience vs. Server Core:** Server Core has no graphical interface and is managed with PowerShell, while Desktop Experience is the familiar Windows interface. I chose Desktop Experience because I wanted the graphical admin tools.

![Server Manager after first login](images/02-server-manager-server-2025.png)

## Part 4: Static IP address

A domain controller needs a fixed address. Clients find it through DNS, and their DNS settings point at its IP, so if DHCP changed the address, logins, domain joins, and Group Policy would fail.

| Setting | Value |
|---|---|
| IP address | 10.0.2.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.0.2.1 |
| Preferred DNS | 10.0.2.10 (itself) |

DNS points at the server itself because DC01 hosts the DNS zone that Active Directory depends on. Active Directory uses DNS to locate domain controllers and services, so without it nothing in the domain can find anything else.

![Static IP configuration](images/03-dc01-static-ip.png)

## Part 5: Promoting DC01 to a domain controller

I installed the **Active Directory Domain Services** role with its management tools, then promoted the server by creating a **new forest** named `landumps.com`, with DNS and Global Catalog enabled and a DSRM (Directory Services Restore Mode) recovery password.

![AD DS role installation](images/04-ad-ds-role-install.png)
![Creating the new forest](images/05-new-forest-landumps-com.png)
![Domain controller options](images/06-domain-controller-options.png)
![NetBIOS name](images/07-netbios-name.png)

The prerequisites check passed. The DNS delegation warning is expected because this lab has no parent DNS zone.

![Prerequisites check](images/08-prerequisites-check.png)

After the automatic reboot, the sign-in screen showed `LANDUMPS\Administrator`, confirming the server was now part of the new domain.

![Domain sign-in](images/09-domain-sign-in.png)

**Key concepts from this step**

- **Forest, tree, and domain:** a domain is the basic unit that holds users, computers, and groups and defines an administrative and replication boundary. A tree is a set of domains sharing a contiguous DNS namespace. A forest is one or more trees sharing a schema and configuration, and it is the outermost security boundary. This lab has a single domain in a single forest.
- **DSRM:** Directory Services Restore Mode is a special boot mode used to repair or restore the Active Directory database while it is offline. It uses its own local administrator password, which is why the wizard asks for it separately from the normal Administrator password.
- **SYSVOL:** a shared folder replicated to every domain controller that stores Group Policy templates and logon scripts, so clients get the same policies from any DC.
- **DNS during promotion:** the wizard creates an Active Directory-integrated DNS zone for the domain and registers the SRV records that tell clients where the domain controller and its services (LDAP, Kerberos) are.

## Part 6: Verifying domain health

In DNS Manager I confirmed the zones the domain created, including `_msdcs.landumps.com` and `landumps.com`.

![DNS zones](images/10-dns-zones.png)

Inside the `_tcp` folder are SRV (service location) records for LDAP, Kerberos, Global Catalog, and password changes. Clients query these records to find a domain controller, which is why the domain stops working if they are missing or wrong.

![SRV records](images/11-dns-srv-records.png)

I then ran `dcdiag`, the built-in domain controller diagnostic tool. The partition tests and the enterprise-level `LocatorCheck` passed. The `SystemLog` test reported a failure. That test flags recent warnings and errors in the System event log, which commonly appear shortly after promotion while services settle.

![dcdiag output](images/12-dcdiag-output.png)
![dcdiag final tests](images/13-dcdiag-end.png)

## Part 7: Organizational units, users, and groups

I built one OU per department, each with a `Users` and a `Computers` OU, plus a top-level `Admin Accounts` OU that sits outside the department policies. Keeping users and computers in separate OUs lets me link user policies and computer policies independently.

![OU structure](images/14-ou-structure.png)

I created eight standard users plus an admin account, following a consistent naming convention, and set new accounts to require a password change at first logon.

![New user wizard](images/15-new-user-wizard.png)
![Password options](images/16-new-user-password-options.png)

Each department has a **security group** holding its users. Group scope is **Global**, because these groups collect people, and under the AGDLP model (Accounts go in Global groups, Global groups go in Domain Local groups, Domain Local groups get the Permissions) that is where users belong. I merged the IT department and helpdesk role into one `IT Helpdesk` group because the team is small. In a larger company I would keep a department group and a separate role group.

![Group members](images/17-security-group-members.png)

## Part 8: Account management and delegation

**Password reset.** I reset a user's password from Active Directory Users and Computers with "User must change password at next logon" checked, the same steps a help desk follows for a forgotten password.

![Reset password](images/19-reset-password.png)

**Account properties.** The Account tab is where I managed logon names, lockout status, expiration, and forced password changes.

![Account properties](images/18-user-account-properties.png)

**Delegation of Control.** I used the Delegation of Control Wizard on the Finance OU to give the Finance security group management rights over its own department's accounts. The tasks I delegated were creating, deleting, and managing user accounts; resetting passwords and forcing a change at next logon; reading user information; creating, deleting, and managing groups; and modifying group membership.

![Delegation: select group](images/20-delegation-select-group.png)
![Delegation: select tasks](images/21-delegation-tasks.png)

Delegation lets an administrator hand specific tasks to a group without granting full domain admin rights. A tighter version, following least privilege, would give a helpdesk group only the password-reset task on one OU (see [Remaining work](#remaining-work)).

## Part 9: Group Policy

I reviewed the existing **Default Domain Policy** first, then created a new desktop-restrictions GPO for the Finance department and linked it to the `Finance > Users` OU. User settings only apply when the GPO is linked to an OU that contains user accounts, which is why I linked it there rather than to the Computers OU.

![Default Domain Policy](images/22-default-domain-policy.png)
![Finance GPO linked to Finance Users](images/23-finance-gpo-linked.png)

**How policies are applied:** GPOs process in the order Local, Site, Domain, then OU (LSDOU), and later policies override earlier ones when settings conflict. Password and account lockout policies for domain accounts must be set at the domain level, which is why I did not put them on a department OU. Inheritance can be blocked on an OU, and a link can be set to Enforced so it cannot be overridden.

## Part 10: Joining a Windows 11 client (in progress)

CLIENT01 is attached to the same `ADLAB` NAT Network as DC01. Windows 11 needs EFI and a TPM enabled in the VM settings before the installer will run.

![CLIENT01 network settings](images/24-client01-network.png)

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| The Windows Server installer only offered Windows 11 editions | I had downloaded a Windows 11 ISO. Both Windows 11 and Server 2025 use build number 26100, so the filename was misleading | Downloaded the Windows Server 2025 Evaluation ISO from the Microsoft Evaluation Center |
| Ctrl+Alt+Del did nothing at the sign-in screen | The host OS intercepted the key combination | Used VirtualBox's Input menu (Keyboard, Insert Ctrl-Alt-Del) |
| `Rename-Computer` was not recognized | I was in Command Prompt, and it is a PowerShell cmdlet | Ran it in PowerShell |
| Promotion wizard still showed the old computer name | A rename does not take effect until a restart | Cancelled the wizard, restarted, confirmed with `hostname`, then promoted |
| DC01 saw a `10.0.2.x` address with my home router as DNS | The adapter was still on plain NAT, not the NAT Network | Created the `ADLAB` NAT Network and attached the adapter to it |
| VM was slow | 2 GB was tight for Server with a desktop | Temporarily raised RAM to 4 GB |

## Remaining work

- Finish joining CLIENT01 to the domain, move it into the right Computers OU, and sign in as a domain user
- Verify the Finance GPO on CLIENT01 with `gpupdate /force` and `gpresult /r`
- Narrow the delegation to password resets only, give it to the `IT Helpdesk` group on one OU, and test that it works there and fails elsewhere
- Re-run `dcdiag` after the domain has settled and record the result

## What I would do next

- Add DHCP and file shares, and apply AGDLP permissions to a shared folder
- Add a second domain controller and check replication with `repadmin`
- Write PowerShell scripts for bulk user creation

## Skills demonstrated

Windows Server administration, Active Directory Domain Services, DNS, Group Policy, VirtualBox networking, IP addressing, troubleshooting and documentation.
