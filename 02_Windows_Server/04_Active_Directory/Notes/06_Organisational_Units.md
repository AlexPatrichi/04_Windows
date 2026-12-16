# 06 – Organisational Units

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory – Organisational Units

## 1. Overview

An **Organisational Unit (OU)** is a special container within Active Directory used to organise and manage users, computers, groups and other objects.

⚡ OUs allow administrators to divide a domain into smaller, more manageable sections without creating separate domains.

The main purposes of OUs are:

- **Organisation:** Groups objects according to the company's structure.
- **Group Policy application:** Allows different settings and restrictions to be applied to users and computers.
- **Delegation of control:** Allows selected users to perform specific administrative tasks without giving them full control over the domain.

## 2. OU Structure

Organisational Units can be created based on departments, locations or administrative requirements.

An OU can also contain other OUs, allowing administrators to create a hierarchical structure.
These are commonly referred to as **parent OUs** and **child OUs**.

**Practical Example:** Imagine we want to organise Acme's Active Directory based on its departments.

![Understanding the OU structure.](../Images/06_OU_Structure.png)

Instead of keeping all users and computers together, we can organise them by department and object type.

This allows us to manage:

- All Sales objects through the Sales OU.
- Sales user accounts through the Sales → Users OU.
- Sales computers through the Sales → Computers OU.

The advantage is not just better organisation. It is the ability to manage different parts of the company independently within the same domain.

## 3. OU Design

An OU structure should reflect the organisation's administrative and management requirements.

There are three common approaches:

![Understanding the OU Design.](../Images/06_OU_Design.png)

These approaches can also be combined within the same domain.

For example, Acme could organise its OUs by location, with separate departmental OUs within each location.

⚡ **An OU structure should be designed around how objects need to be managed, not simply how the company is organised.**

## 4. OUs and Group Policy

Organisational Units allow administrators to apply different Group Policies to different users and computers within the same domain.

A **Group Policy Object (GPO)** is a collection of configuration settings that can be linked to an OU.

### Practical Example

Acme wants to restrict access to the Control Panel for Sales employees.

1. The administrator creates a GPO that restricts access to the Control Panel.
2. The administrator links the GPO to the Sales OU.
3. The applicable user accounts within the Sales OU receive the policy.
4. Employees in other departments remain unaffected by this GPO.

![Understanding the Group Policy Object (GPO).](../Images/06_GPO.png)

### Policy Inheritance

By default, Group Policies linked to a parent OU are inherited by its child OUs.

For example, a GPO linked to the Sales OU can also apply to users and computers within its child OUs, depending on the policy settings.

⚡ **OUs determine where policies can be targeted, while GPOs define the settings to be applied.**

## 5. Delegation of Control

**Delegation of Control** allows administrators to assign specific administrative permissions to users or groups within an OU.

This allows administrative responsibilities to be shared without granting full domain administrator privileges.

### Practical Example

Acme wants its IT support team to manage user accounts within the Sales OU.

The domain administrator delegates the following permissions to the IT support group:

- Reset user passwords.
- Unlock user accounts.
- Modify selected user attributes.

The IT support team can perform these tasks within the Sales OU without receiving administrative control over other departments.

![Understanding Delegation of Control.](../Images/06_Delegation_of_Control.png)

Delegation supports the **Principle of Least Privilege**, which means granting users only the permissions necessary to perform their tasks.

⚡ **Delegation allows administrators to control who can manage objects, what they can do and where they can do it.**

## 6. Best Practices

When designing and managing Organisational Units:

- **Plan the structure:** Design OUs around administrative and Group Policy requirements.
- **Use meaningful names:** Choose clear and consistent names for OUs.
- **Keep the structure simple:** Avoid unnecessary levels of nested OUs.
- **Follow the Principle of Least Privilege:** Delegate only the administrative permissions required.
- **Protect OUs from accidental deletion:** Enable protection to prevent unintended removal.
- **Document the structure:** Record the purpose of each OU and its associated policies and delegated permissions.