# 03 – Domain Controllers

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory – Domain Controllers

## 1. Overview

A **Domain Controller (DC)** is a server configured to run Active Directory Domain Services (AD DS).

Domain Controllers provide the services required to operate and maintain a Windows domain.

## 2. Domain Controller Responsibilities

| Responsibility | Description |
|---|---|
| Directory management | Stores and manages directory objects and their attributes. |
| Authentication | Verifies the identity of users and computers. |
| Authorisation support | Provides identity and group membership information used in access control. |
| Group Policy | Makes centrally managed policies available to users and computers. |
| Replication | Synchronises directory information between Domain Controllers. |

## 3. Domain Controller Components

### Active Directory Database (NTDS.dit)

`NTDS.dit` is the database used by AD DS to store directory information.

It contains:

- Users, computers, groups and other directory objects.
- Object attributes.
- Group memberships.
- Protected account credential information.
- Schema and configuration information.

**Default location:** `C:\Windows\NTDS\ntds.dit`

### System Volume (SYSVOL)

**SYSVOL** is a shared folder on a Domain Controller that stores files required to support domain operations, including:

- Group Policy files.
- User logon and logoff scripts.
- Computer startup and shutdown scripts.

**Default location:** `C:\Windows\SYSVOL`

⚡ **SYSVOL** contents are automatically replicated between Domain Controllers within the same domain.

### NTDS.dit vs SYSVOL

| NTDS.dit | SYSVOL |
|---|---|
| Database | Shared folder |
| Directory objects and attributes | Policy files and scripts |
| Directory information | File-based domain configuration |
| Active Directory replication | DFS Replication (DFSR) in modern domains |

**Practical example:**

An administrator creates a Group Policy that prevents users from accessing the Control Panel.

![How NTDS.dit and SYSVOL work together](../Images/03_NTDS_and_SYSVOL.png)

- `NTDS.dit` stores information about the Group Policy,
  including its links and permissions.
- `SYSVOL` stores the actual policy settings.

The client computer retrieves the applicable policy information and settings from the Domain Controller.  
The client computer applies the policy locally, preventing the user from accessing the Control Panel.  

Both components work together to support Group Policy.

⚡ **NTDS.dit stores directory information, while SYSVOL stores shared domain policy files and scripts.**

## 4. Types of Domain Controllers

### Writable Domain Controller (RWDC)

A **Writable Domain Controller** allows authorised administrators to read and modify directory information.

It supports operations such as:

- Creating and deleting accounts.
- Changing passwords.
- Modifying group memberships.
- Updating object attributes.

### Read-Only Domain Controller (RODC)

A **Read-Only Domain Controller** maintains a read-only copy of the Active Directory database.

Directory changes must be performed on a writable Domain Controller and then replicated to the RODC.

⚡ RODCs are particularly useful in branch offices where physical security or IT support is limited.

![Types of Domain Controllers](../Images/03_Domain_Controller_Types.png)

**Practical Example:** Acme has two offices.
1. Southampton (Head Office)
- The administrator can use DC01 to create users, change passwords, modify groups and update directory information.

2. Bournemouth (Branch Office)
- DC02 receives directory updates from a writable Domain Controller. It can authenticate users locally when the necessary credentials are cached, but it cannot directly modify directory objects.

If a user needs to change their password, the request must be handled by a writable Domain Controller (DC01).

## 5. Active Directory Replication

**Active Directory Replication** is the process of synchronising directory information between Domain Controllers.

Each Domain Controller maintains its own local database.

![Writable and Read-Only Domain Controller Replication](../Images/03_Domain_Controller_Replication.png)

### Multi-Master Replication

Multiple writable Domain Controllers can accept directory changes independently.

For example, if DC01 and DC02 are both writable:

- An account created on DC01 is replicated to DC02.
- An account created on DC02 is replicated to DC01.

### Read-Only Replication

An RODC receives directory changes from writable Domain Controllers but does not replicate directory changes back to them.

For example:

1. John's account is created on writable DC01.
2. The account information is replicated to read-only DC02.
3. DC02 can now recognise John's account.

⚡ Writable Domain Controllers support multi-master replication, while RODCs receive directory changes through one-way replication.

## 6. Redundancy and High Availability

Multiple Domain Controllers improve the availability and reliability of domain services.

For example, if DC01 becomes unavailable, a healthy writable DC02 can continue providing domain services, provided replication, network connectivity and DNS are working correctly.

| Concept | Description |
|---|---|
| Redundancy | Having multiple Domain Controllers providing the same services. |
| High Availability | Maintaining domain services when a Domain Controller fails. |
| Single Point of Failure (SPOF) | A component whose failure can interrupt service availability. |

⚡ Multiple writable Domain Controllers can operate simultaneously rather than waiting for another server to fail.

### Replication vs Backups

Replication synchronises both intentional and accidental changes.

For example, if an administrator accidentally deletes a user account on DC01, the deletion is also replicated to DC02.

| Mechanism | Purpose |
|---|---|
| Replication | Maintains consistent directory information. |
| Redundancy | Maintains service availability. |
| Backups | Allow recovery following data loss, corruption or administrative mistakes. |

⚡ **Replication is not a replacement for backups.**

## 7. Domain Controller Promotion

**Promotion** is the process of configuring a Windows Server with AD DS to become a Domain Controller.

The main steps are:

1. Prepare Windows Server.
2. Install the AD DS role.
3. Promote the server to a Domain Controller.

During promotion, the administrator selects one of the following deployment options:

| Deployment Option | Description |
|---|---|
| Add a new forest | Creates a new forest and its root domain. |
| Add a new domain to an existing forest | Creates a child domain or a new tree domain. |
| Add a domain controller to an existing domain | Adds another Domain Controller to an existing domain. |

**Practical example:**

| Server | Deployment Option | Result |
|---|---|---|
| DC01 | Add a new forest | Creates `acme.local`. |
| DC02 | Add a domain controller | Becomes an additional DC for `acme.local`. |
| DC03 | Add a new domain | Creates `uk.acme.local` within the existing forest. |

⚡ Adding a Domain Controller does not necessarily mean creating a new domain.