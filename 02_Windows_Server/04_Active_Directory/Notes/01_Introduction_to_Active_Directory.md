# 01 — Introduction to Active Directory

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory Fundamentals

## 1. Overview

In our previous lessons, we explored **workgroup environments**, where each computer manages its own users, groups, permissions and security policies.

Although this approach is suitable for small networks, it becomes difficult to manage as an organisation grows.

⚡ Active Directory addresses these challenges by providing **centralised network administration**.

## 2. What is Active Directory (AD)?

**Active Directory (AD)** is a family of Microsoft directory service technologies designed to manage identities, network resources, authentication and security.

The Active Directory family includes several services, each with a specific purpose.

![The Active Directory family.](../Images/01_Active_Directory_Family.png)

| Service | Purpose |
|---|---|
| AD DS — Domain Services | Centrally manages users, computers, groups and domain logins. |
| AD LDS — Lightweight Directory Services | Stores and manages information needed by applications without requiring a domain. |
| AD CS — Certificate Services | Creates and manages digital certificates used to verify identities and secure communications. |
| AD FS — Federation Services | Allows users to access applications across different organisations using their existing accounts. |
| AD RMS — Rights Management Services | Controls who can open, edit, copy, print or share protected documents. |

> In Windows domain environments, the terms **AD** and **AD DS** are often used interchangeably.

## 3. Active Directory Domain Services (AD DS)

**Active Directory Domain Services (AD DS)** is a Windows Server role that provides the services required to create, manage and operate a Windows domain.

AD DS is the service that makes this directory useful and operational within a Windows domain.

### Responsibilities of AD DS

- Storing and managing directory information.
- Authenticating users and computers.
- Creating and managing domain accounts.
- Providing information about group membership.
- Supporting resource access control and Group Policy.
- Replicating directory information between Domain Controllers.

### Directory Structure

⚡ Unlike a file system such as NTFS, which stores files and folders, AD DS stores structured information about **network objects, their attributes and relationships**.

| Object Class | Individual Objects |
|---|---|
| User | John, Sarah, Alex |
| Computer | PC01, PC02, Server01 |
| Group | Sales, Finance, IT |
| Organisational Unit (OU) | Sales Department, Finance Department |

Each **individual object** belongs to an **object class (type)** and contains **attributes** that describe it, such as a username, email address or computer name.

- **Object Class:** Defines the type of object, such as a user, computer, group or organisational unit.
- **Individual Object:** An individual instance of an object class.
- **Attributes:** Information that describes an individual object.

**Practical example:**

John is an individual object belonging to the User object class.

| Component | Example |
|---|---|
| Object Class | User |
| Object | John |
| First Name | John |
| Last Name | Smith |
| Username | jsmith |
| Department | Sales |
| Email | john@example.com |

In this example, John is one object with multiple attributes. Sarah and Alex would be separate objects belonging to the same User object class.

### Directory Database

In an Active Directory domain, directory information is stored in a database called `NTDS.dit`, located on a **Domain Controller**.

The database contains the objects, their attributes and relationships.

⚡ The database holds the information, while AD DS provides the services that manage and use that information.

## 4. Domain and Domain Controller (DC)

### Domain
A **domain** is a logical grouping of users, computers, groups and other objects that share a centrally managed directory.

⚡A domain represents a defined area within which resources, activities or entities share a common purpose, authority or set of rules.

For example, an organisation could create a domain called `lab.local` containing its employees, computers and security groups.

### Domain Controller (DC)

A **Domain Controller** is a server configured to run Active Directory Domain Services and provide domain authentication and directory services.

To configure a Domain Controller:

1. Install Windows Server.
2. Install the Active Directory Domain Services (AD DS) role.
3. Promote the server to a Domain Controller.
- **Promotion** is the process of configuring a Windows Server with AD DS to become a Domain Controller for a new or existing domain.
4. Create a new domain or join an existing domain.

⚡ Installing the AD DS role alone does not make a server a Domain Controller. The server must also be promoted.

### Domain Controller Components

![Domain Controller Components](../Images/01_Domain_Controller_Components.png)

The diagram illustrates the relationship between the Domain Controller, AD DS and the Active Directory database.

- **Domain Controller:** The server hosting the domain services.
- **AD DS:** Provides the functionality to manage and use directory information.
- **NTDS.dit:** Stores directory objects, their attributes and relationships.

## 5. Core Functions of Active Directory

### Centralised User and Group Management

Administrators can create, modify, disable and delete domain accounts and manage group membership centrally.

### Authentication and Authorisation

- **Authentication:** Verifies your identity — Who are you?
- **Authorisation:** Determines what you are permitted to access — What are you allowed to do?

⚡ AD DS primarily uses Kerberos for authentication, although NTLM is also supported in certain situations.

### Group Policy

Group Policy allows administrators to centrally configure user and computer settings through Group Policy Objects (GPOs).

Examples include: password policies, firewall settings, system restrictions and automatic network drive mapping.

### Resource Location and Access Control

Active Directory helps users and computers locate directory-published resources and domain services.

Security groups simplify resource access by allowing permissions to be assigned to groups rather than individual users.

### DNS Integration

AD DS relies on DNS to help computers locate Domain Controllers and other domain services.

⚡ Incorrect DNS configuration can cause problems with domain membership and authentication.

## 6. Why Do We Need Active Directory?

Imagine an organisation with three employees and three computers. Each employee needs to sign in to all three computers using their own account.

![Workgroup vs Active Directory](../Images/01_Workgroup_vs_Active_Directory.png)

### Workgroup Environment

Each computer maintains its own local accounts in its Security Accounts Manager (SAM) database.

- Total accounts required: **9**
- User accounts and passwords are managed individually on each computer.
- Password changes do not automatically apply to other computers.

### Active Directory Domain Environment

Employee accounts are created and managed centrally in Active Directory.

- Total domain accounts required: **3**
- Employees can use their existing domain accounts to sign in to authorised domain computers.
- Password changes are managed centrally.

⚡ Active Directory reduces administrative work and simplifies account management as an organisation grows.

### Workgroup vs Active Directory Domain

| Feature | Workgroup | Active Directory Domain |
|---|---|---|
| Administration | Decentralised | Centralised |
| User Accounts | Local users | Domain users |
| Security Groups | Local groups | Domain groups |
| Account Database | SAM | NTDS.dit |
| Authentication | Individual computers | Domain Controllers |
| Authentication Protocol | Typically NTLM | Primarily Kerberos |
| Security Policies | Local Security Policy | Group Policy (GPOs) |
| Scalability | Limited | High |
| Domain Controller | Not required | Required |

⚡ The underlying networking and security concepts remain similar. What changes is where and how they are managed.

## 7. Benefits of Active Directory

- **Centralised Management:** Simplifies network administration.
- **Improved Security:** Provides consistent security policies and controlled resource access.
- **Single Sign-On (SSO):** Authenticate once and access supported, authorised resources without repeatedly entering credentials.
- **Scalability:** Supports multiple departments and geographical locations.
- **Integration:** Works with other technologies such as DNS and Distributed File System (DFS).

⚡ Active Directory forms the foundation of centralised Windows network administration.