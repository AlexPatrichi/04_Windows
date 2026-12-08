# Windows Server Network Models

**Network Applications | Solent University**

## 🎯 Objective

To understand the two primary Windows Server network models, how they manage users and resources, and the differences between decentralised and centralised management.

## 🧠 Introduction to Windows Server Network Models

Windows Server supports two primary network models for managing users, computers and resources:

- **Workgroup** — decentralised management.
- **Domain (Active Directory)** — centralised management.

⚡The main difference between these two models is **how user accounts, authentication and security settings are managed across the network.**

![Windows Workgroup vs Domain Architecture](../Images/00-workgroup-vs-domain-architecture.png)

### 📋 Understanding the Difference – Practical Example

Imagine a company with 20 Windows computers. The network administrator needs to apply the same password security policy to all computers.

**Workgroup (Decentralised Management):**

- Each computer manages its own security settings.
- The administrator needs to configure the password policy individually on each of the 20 computers.
- If the policy changes, each computer needs to be updated separately.

**Domain (Centralised Management):**

- Security policies can be managed centrally through Active Directory and Group Policy.
- The administrator configures the password policy centrally.
- The policy is automatically applied to the relevant domain computers.

> ⚡ The fundamental difference between these two network models is not how computers are physically connected, but how they are managed.

Both network models can use the same network infrastructure, including switches, routers, Ethernet cables and TCP/IP protocols.

## 🧠 Workgroup vs Domain – Comparison

| Feature | Workgroup | Domain |
|---|---|---|
| Management | Decentralised — each computer manages its own users. | Centralised — domain users are managed through Active Directory. |
| Scale | Suitable for small networks (typically 10–20 computers). | Suitable for medium and large enterprise networks. |
| User Database | Stored locally in SAM (Security Account Manager). | Stored centrally in AD DS (Active Directory Domain Services). |
| Authentication | Each computer handles its own user authentication. | Domain user authentication is managed by Domain Controllers. |
| Administration | Each computer is configured separately. | Computers can be managed centrally. |
| Cost & Complexity | Simple to configure and relatively low cost. | Requires additional server infrastructure and is more complex to configure. |

> ⚡ Both network models allow computers to communicate and share resources. The main difference is how the network is managed.

## 🧠 When to Use Each Network Model

### Workgroup

A Workgroup is suitable when:

- The network has a small number of computers.
- Centralised management is not required.
- The organisation has a limited IT budget.
- The network is simple and easy to manage.

**Examples:** Home networks, small offices and laboratory environments.

### Domain

A Domain is suitable when:

- The organisation has many users and computers across different departments.
- Centralised user and resource management is required.
- Different departments require different access permissions.
- Consistent security policies are needed across the network.
- The organisation expects to grow.

**Examples:** Schools, universities, medium-sized businesses and large enterprises.

> ⚡ Choosing the right network model depends on the size, security requirements and administrative needs of the organisation.

## 📌 Key Concepts to Remember

- Windows supports two primary network models: Workgroup and Domain.
- A Workgroup uses decentralised management.
- A Domain uses centralised management through Active Directory.
- Both models allow computers to communicate and share resources.
- Centralised management makes larger networks easier to administer.
- Choosing the right network model depends on the organisation's size, security requirements and administrative needs.

## 🔐 Security Relevance

The network model influences how security is managed across an organisation.

- In a Workgroup, security settings are managed individually, making it more difficult to maintain consistent security across multiple computers.
- In a Domain, security policies and user access can be managed centrally, making it easier to maintain consistent security across the network.

⚡ Centralised management helps reduce configuration errors, manage access permissions and enforce organisational security policies.