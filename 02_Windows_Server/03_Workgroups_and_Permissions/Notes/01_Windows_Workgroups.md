# Windows Workgroups

**Network Applications | Solent University**

## 🎯 Objective

- Understand how Windows Workgroups operate.
- Understand how computers independently manage users and resources.
- Identify the advantages, limitations and security implications of decentralised network management.

## 🧠 Workgroup - Concept and Theory 

A **Windows Workgroup** is a **decentralised, peer-to-peer (P2P) network model** that allows computers to communicate and share resources without requiring a central authentication server.

Each computer is responsible for managing its own local user accounts, passwords, groups and security settings.

Each computer maintains its own **Security Account Manager (SAM) database**, which stores local account information and password hashes.

When a user attempts to access a shared resource on another computer, the computer hosting the resource uses its own SAM database to authenticate the user. It then checks whether the user has the required permissions to access the resource.

> NOTE: **SAM databases** are managed independently and are not shared or synchronised between computers.

![Windows Workgroup Architecture](../Images/01-windows-workgroup-architecture.png)

## 🧠 Workgroup Architecture

A Windows Workgroup follows a peer-to-peer (P2P) architecture, where computers operate independently without a central administrative authority over the others.

Each computer can act as:

- **Client**  — accesses resources provided by another computer.
- **Server**  — provides resources to other computers.
- **Both**    — accesses and provides resources.

📋 **Practical Example:**

- PC01 can share a folder with PC02, while PC02 can share a printer with PC03.
- Each computer controls access to its own resources.

### Windows Server in a Workgroup

A Windows Server can operate within a Workgroup without Active Directory or a Domain Controller.

It can provide services such as:

- Centralised file storage.
- Shared folders and printers.
- Local user and group management.
- Access control to its own resources.

| Component | Management Model |
|---|---|
| File storage | Can be centralised |
| User accounts across the network | Decentralised |
| Authentication | Decentralised |
| Computer security settings | Decentralised |

Although resources can be stored centrally on a Windows Server, each computer continues to manage its own local user accounts and security settings.

> ⚡ Centralised resource storage does not necessarily mean centralised network management.

### Workgroup Membership

Windows computers can be assigned to a Workgroup using a common Workgroup name, such as `WORKGROUP` or `FINANCE`.

Using the same Workgroup name helps organise computers within a network.

However, belonging to the same Workgroup does not mean that computers automatically:

- Share user accounts or passwords.
- Share files and folders.
- Grant access to each other's resources.
- Share security settings.

Each computer remains independently managed.

> ⚡ A Workgroup name provides logical organisation, not centralised management or automatic access to resources.

## 🧠 How Resource Sharing Works

In a Windows Workgroup, computers can share resources such as files, folders and printers across the network.

Each computer is responsible for managing and controlling access to its own shared resources.

📋 **Practical Example**

Consider a Workgroup with two Windows computers:

- **PC01** — John's workstation (client).
- **PC02** — hosts a shared folder called `Sales` (server).

John is logged into PC01 and wants to access the shared Sales folder located on PC02.

John requests access using the following network path: `\\PC02\Sales`

Before granting access, PC02 performs two important security processes:

![Resource access in a Windows Workgroup](../Images/01-resource-access-in-a-windows-workgroup.png)

If authentication is successful and John has the required permissions, access is granted. Otherwise, access is denied.

> ⚡ The computer hosting the shared resource is responsible for verifying the user's identity and controlling access to that resource.

## 🧠 Advantages and Limitations of Windows Workgroups

### Advantages

- **Simple configuration** — easy to set up without Active Directory.
- **Lower cost** — no dedicated Domain Controller is required.
- **Independence** — each computer manages its own users, resources and security settings.
- **Resource sharing** — computers can share files, folders and printers across the network.

### Limitations

- **No centralised administration** — each computer must be managed individually.
- **Independent user accounts** — user accounts and passwords are not synchronised between computers.
- **Inconsistent security settings** — maintaining the same security policies across all computers can be difficult.
- **Limited scalability** — administration becomes more time-consuming as the number of users and computers increases.
- **Complex access management** — managing access to resources across multiple computers becomes increasingly difficult.

> ⚡ Workgroups are simple to implement but become more difficult to manage as the network grows.

## 📌 Key Concepts to Remember

- A Windows Workgroup is a decentralised, peer-to-peer (P2P) network model.
- Each computer independently manages its own local users, groups and security settings.
- Each computer maintains its own SAM database.
- Computers can act as clients, servers or both.
- A Windows Server can provide centralised file storage without Active Directory.
- Workgroup membership does not automatically grant access to shared resources.
- Authentication verifies the user's identity, while authorisation determines what the user is allowed to access.
- Workgroups are simple to implement but become more difficult to manage as the network grows.

## 🔐 Security Relevance

In a Windows Workgroup, each computer is individually responsible for its own security.

Without centralised security management, maintaining consistent security settings across the network can be challenging.

To maintain a secure Workgroup environment, administrators should:

- Use strong passwords for local user accounts.
- Assign users only the permissions they need.
- Configure shared resources securely.
- Maintain consistent security settings across computers.
- Keep operating systems updated.

> ⚡ The security of a Workgroup depends on how securely each individual computer is configured and managed.