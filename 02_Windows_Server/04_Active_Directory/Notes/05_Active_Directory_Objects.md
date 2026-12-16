# 05 – Active Directory Objects

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory – Objects

## 1. Overview

An **Active Directory Object** is an individual entity stored and managed within Active Directory.

For example, when an administrator creates a domain user account, Active Directory creates a user object containing information about that account.

Objects represent different entities within an organisation, such as employees, computers, groups and network resources.

Each object belongs to an **object class**, which defines what type of object it is and what information it can contain.

## 2. Common Active Directory Objects

| Object class | Purpose | Example |
|---|---|---|
| User | Represents a user account. | John Smith |
| Computer | Represents a computer account within the domain. | PC01 |
| Group | Collects users, computers or other groups into a single unit. | Sales_Staff |
| Organisational Unit (OU) | Organises objects within the domain. | Sales |
| Contact | Stores contact information without providing a login account. | External Supplier |
| Printer | Represents a published network printer. | Sales_Printer |

![Illustrative organisation of objects within the Sales department.](../Images/05_Understanding_the_Objects.png)

⚡ Each object serves a different purpose within Active Directory.

## 3. Object Attributes

An **attribute** is an individual piece of information that describes an Active Directory object.

Each object contains a collection of attributes, depending on its object class.

The **Active Directory Schema** defines which attributes each object class can contain.

### Common Object Attributes

| Object class | Example attributes |
|---|---|
| User | First name, last name, username, department, email address. |
| Computer | Computer name, DNS hostname, operating system. |
| Group | Group name, description, members, group type. |
| Organisational Unit | Name, description. |
| Printer | Printer name, location, network path. |

### Practical Example

Acme has two employees working in different departments.

| Attribute | User object 1 | User object 2 |
|---|---|---|
| First name | John | Sarah |
| Last name | Smith | Brown |
| Username | jsmith | sbrown |
| Department | Sales | Finance |
| Email | jsmith@acme.local | sbrown@acme.local |

Both objects belong to the User object class and follow the same structure, but their attributes contain different values.

Administrators can view and modify many of these attributes using Active Directory Users and Computers (ADUC).

⚡ **The schema defines the structure, the object represents the entity, and its attributes store the information.**

## 4. Object Identifiers

Imagine Acme has two employees called John Smith. Both have the same first name and last name.

How does Active Directory distinguish between them?

Active Directory uses identifiers to distinguish objects, manage their permissions and locate them within the directory.

There are three important identifiers:

| Identifier | Full name | Purpose |
|---|---|---|
| GUID | Globally Unique Identifier | Uniquely identifies an object. |
| SID | Security Identifier | Identifies users, computers and security groups for authentication and access control. |
| DN | Distinguished Name | Identifies an object's name and location within Active Directory. |

### Practical Example

Imagine John Smith works in the Sales department.

![Understanding Object Identifiers.](../Images/05_Object_Identifiers.png)

- **GUID:** Identifies John's user object, even if his name changes.
- **SID:** Allows Windows to identify John's account when checking access permissions.
- **DN:** Identifies where John's user object is located within Active Directory.

John's Distinguished Name might look like this: `CN=John Smith,OU=Sales,DC=acme,DC=local`

| Component | Description |
|---|---|
| CN | Common Name – John Smith |
| OU | Organisational Unit – Sales |
| DC | Domain Component – acme.local |

If John moves from the Sales OU to the Finance OU within the same domain:

- His GUID remains unchanged.
- His SID remains unchanged.
- His DN changes to reflect his new location.

⚡ **GUID identifies the object, SID identifies its security identity, and DN identifies its location within the directory.**

## 5. Object Containers

Active Directory uses containers to organise objects within a domain.

There are two main types of containers used for organising objects:

- **Default containers:** Created automatically when an Active Directory domain is created.
- **Organisational Units (OUs):** Special containers that administrators can create to organise objects according to the company's needs.

![Understanding Object Containers.](../Images/05_Object_Containers.png)

### Default Containers

| Container | Purpose |
|---|---|
| Users | Stores built-in and default user and group accounts. |
| Computers | Stores computer accounts by default when computers join the domain. |
| Builtin | Stores built-in security groups. |

### Containers vs Organisational Units

Both containers and OUs can hold objects, but OUs allow administrators to link Group Policies directly and organise objects into a custom structure.

For example, instead of keeping all employee accounts in the default Users container, Acme can create separate OUs for Sales, Marketing, Warehouse, Support and Finance.

⚡ **Containers hold objects, while OUs provide additional control over how those objects are organised and managed.**

## 6. Object Management

Administrators can manage Active Directory objects centrally using **Active Directory Users and Computers (ADUC)** or PowerShell.

### Common Management Operations

| Operation | Purpose |
|---|---|
| Create | Adds a new object to Active Directory. |
| Modify | Changes an object's attributes. |
| Move | Moves an object to another container or OU. |
| Disable | Prevents a user or computer account from authenticating without deleting it. |
| Delete | Removes an object from the active directory structure. |

### Practical Example

Imagine John Smith joins Acme as a Sales employee.

1. The administrator creates John's user account.
2. John is added to the appropriate security group.
3. John moves to Finance, so the administrator updates his department, OU and group membership.
4. John leaves the company, so the administrator disables his account.
5. The account can later be deleted when it is no longer required.

⚡ **Active Directory allows administrators to manage objects centrally throughout their lifecycle.**