# 02- Active Directory Architecture

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory Architecture

## 1. Overview

Active Directory uses a **hierarchical structure** to organise and manage users, computers, groups and other network resources.

Architecture defines how objects are organised, how trust is established, and how policies are enforced.

The main components of the logical structure are:

- Forest
- Tree
- Domain
- Organisational Unit (OU)
- Object

## 2. Active Directory Hierarchy

The following example illustrates how an organisation could structure its Active Directory environment:

![Active Directory Hierarchy](../Images/02_Active_Directory_Hierarchy.png)

### 2.1 Forest

A **Forest** is the highest level of the Active Directory structure. It contains one or more domain trees and represents the overall security boundary of Active Directory.

All domains within the same forest share:

- A common Schema.
- A common configuration.
- Global Catalog functionality.
- Automatic trust relationships.

A forest could represent a large organisation that owns multiple companies.

#### Active Directory Schema

The **Active Directory Schema** acts as a blueprint that defines the structure and rules for objects stored in Active Directory.

It determines:

- Which object classes can exist.
- Which attributes each object class can contain.
- Which attributes are required or optional.
- What types of values attributes can contain.

![Active Directory Schema](../Images/02_Active_Directory_Schema.png)

All domains within the same forest share a common Schema, ensuring that directory objects follow the same structure and rules.

The Schema defines the structure of an object, while the directory object contains the actual values.

![Schema vs Directory Object](../Images/02_Schema_vs_Directory_Object.png)

The Schema is stored within the Active Directory database (`NTDS.dit`).

⚡ Schema changes affect the entire forest and must be carefully managed.

### Global Catalog (GC)

The **Global Catalog (GC)** provides a searchable directory of objects from across the entire forest.

The Global Catalog allows the administrator to search across all domains from a single search point.

#### How the Global Catalog Works

A Domain Controller configured as a Global Catalog server stores:

- A full copy of directory objects from its own domain.
- A partial copy of directory objects from all other domains within the forest.

The partial copy contains only selected attributes of each object(users, groups, departments), providing enough information to locate objects and support forest-wide operations. This reduces storage requirements and replication traffic.

This is similar to a library catalogue, which helps locate books without containing their entire contents.

![Global Catalog](../Images/02_Global_Catalog.png)

#### Global Catalog Main Functions

| Function | Description |
|---|---|
| Forest-wide searches | Locates users, computers, groups and other objects across domains. |
| Authentication support | Provides universal group membership information during domain logon. |
| Resource discovery | Helps locate resources published in Active Directory. |


The Global Catalog is a feature of AD DS, and its information is stored within `NTDS.dit`.

It does not require a separate server role or a separate database file.

⚡ The first Domain Controller in a new forest is automatically configured as a Global Catalog server. Additional Domain Controllers can provide this functionality to improve availability and performance.

### Trust Relationships

A **Trust Relationship** allows one domain to recognise user accounts from another domain.

![Trust Relationships](../Images/02_Trust_Relationships_Infographic.png)

A trust relationship allows John to use his existing domain account without requiring a separate account in the other domain.

⚡ **Trust enables authentication across domains, but does not automatically grant access to resources.**

#### Trust Characteristics

Trust relationships can differ in their direction and how far they extend.

![Trust Characteristics](../Images/02_Trust_Characteristics_Infographic.png)

⚡ Within the same Active Directory forest, parent-child and tree-root trusts are automatically created as two-way and transitive.

#### Types of Trust Relationships

| Trust Type | Description | Creation |
|---|---|---|
| Parent-child | Connects a parent domain with its child domain. | Automatic |
| Tree-root | Connects the root domains of different trees within the same forest. | Automatic |
| External | Connects specific domains in different forests. | Manual |
| Forest | Connects two separate Active Directory forests. | Manual |
| Realm | Connects an AD domain with a non-Windows Kerberos realm. | Manual |

⚡ Trust relationships within the same forest are automatically established when new domains or trees are created. Trust relationships with external environments must be configured manually by an administrator.

### 2.2 Tree

A **Tree** is a collection of one or more domains that share a common DNS naming hierarchy.

**Practical example:**

| Domain Name | Description |
|---|---|
| acme.local | Root domain |
| uk.acme.local | Child domain |
| de.acme.local | Child domain |

These domains belong to the same tree because their names follow the same DNS naming structure.

⚡ A forest can contain multiple trees with different DNS namespaces, such as `acme.local` and `contoso.local`.

### 2.3 Domain

A **Domain** is a logical grouping of users, computers, groups and other objects managed through a central directory.

Each domain has its own:

- Directory objects.
- Domain Controllers.
- Domain-level policies.
- Administrative arrangements.

Different domains can operate independently in many administrative matters while remaining part of the same forest.

### 2.4 Organisational Unit (OU)

An **Organisational Unit (OU)** is a container used to organise objects within a domain.

For example, a company could create separate OUs for:

- Sales
- Finance
- Marketing
- Warehouse
- IT

⚡ OUs make it easier to organise resources, apply different Group Policies and delegate administrative responsibilities.

### 2.5 Object

An **Object** is an individual entity stored in Active Directory, such as a user, computer or group.

Each object belongs to an object class and contains attributes that describe it.

### 2.6 Understanding the Hierarchy

![Understanding the Hierarchy](../Images/02_Organisational_Hierarchy.png)

When the first Domain Controller is promoted using the **Add a new forest** option, the forest, first tree and root domain are created together.

For example, entering `acme.local` establishes:

- Forest: `acme.local`
- Tree: `acme.local`
- Root Domain: `acme.local`

⚡ A single forest, tree and domain can support an entire organisation, including multiple departments and geographical locations.
