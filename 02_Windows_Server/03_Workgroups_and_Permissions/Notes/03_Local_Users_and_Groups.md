# Local Users and Groups Management

**Network Applications | Solent University**

## 🎯 Objective

- Understand what local user accounts and groups are.
- Identify the different types of Windows user accounts.
- Understand the purpose of built-in Windows groups.
- Understand how groups simplify permission management.
- Understand the principle of least privilege.
- Identify the tools used to manage local users and groups.

## 🧠 Local User Accounts

A **local user account** is an account created and managed on an individual Windows computer.

Its account information is stored in the computer's SAM database.

Local user accounts allow users to log into a computer and access resources according to their assigned permissions.

> ⚡ In a Windows Workgroup, local user accounts are managed independently on each computer.

## 🧠 Types of User Accounts

Windows provides two main types of user accounts: **Administrator** and **Standard User**.

| Account Type | Description |
|---|---|
| Administrator | Can manage system settings, install software, create user accounts and manage permissions. |
| Standard User | Can use applications and access resources according to assigned permissions, but cannot make administrative changes without approval. |

📋 **Practical Example:**

- An IT administrator uses an Administrator account to configure and manage Windows Server.
- A Sales employee uses a Standard User account to perform daily tasks and access departmental resources.

> ⚡ Users should only have the level of access required to perform their daily tasks.

## 🧠 Local Groups

A **local group** is a collection of user accounts managed on an individual Windows computer.

Instead of assigning permissions to each user individually, administrators can assign permissions to a group and add users to that group.

Users receive access according to the permissions assigned to the groups they belong to.

📋 **Practical Example:**

Consider a company with three employees working in the Sales department.

![Group-based permission management.](../Images/03-group-permission-management.png)

Instead of granting each employee permission to access the Sales folder individually, the administrator grants permission to the Sales group.

All three employees can then access the folder through their group membership.

The same approach can be used across different departments.

| Group | Assigned Resource |
|---|---|
| Sales | Sales folder |
| Marketing | Marketing folder |
| Warehouse | Warehouse folder |
| Support | Support folder |
| Finance | Finance folder |

If an employee moves from Sales to Finance, the administrator removes them from the Sales group and adds them to the Finance group.

### Benefits of Using Groups

- Simplifies permission management.
- Reduces administrative workload.
- Provides consistent access permissions.
- Makes it easier to manage new and existing employees.

## 🧠 Built-in Windows Groups

Windows provides **built-in groups** that allow administrators to assign common levels of access to users.

### Common Built-in Groups

| Group | Description |
|---|---|
| Administrators | Members have administrative control over the computer. |
| Users | Members can perform everyday tasks without administrative privileges. |
| Guests | Members have limited access to the computer. |
| Remote Desktop Users | Members are permitted to connect remotely using Remote Desktop, subject to security settings. |
| Backup Operators | Members can back up and restore files, even when normal file permissions would prevent access. |

📋 **Practical Example:**

If an employee needs to connect remotely to Windows Server, the administrator can add their account to the **Remote Desktop Users** group instead of the Administrators group.

This allows the employee to connect remotely, provided Remote Desktop is enabled, without granting unnecessary administrative privileges.

> ⚡ Built-in groups simplify administration by providing predefined levels of access.

### Built-in Groups vs Custom Groups

Windows provides built-in groups by default, while administrators can create custom groups to meet organisational needs.

| Built-in Groups | Custom Groups |
|---|---|
| Provided by Windows. | Created by administrators. |
| Have predefined permissions or privileges. | Permissions are assigned by administrators. |
| Used for common system functions. | Used for specific organisational needs. |
| Example: Administrators, Users. | Example: Sales, Finance, Marketing. |

> ⚡ Built-in groups help manage system access, while custom groups help manage access based on organisational needs.

## 🧠 Principle of Least Privilege

The **Principle of Least Privilege (PoLP)** is a security principle that ensures users receive only the permissions and privileges necessary to perform their job responsibilities.

📋 **Practical Example:**

| User | Required Access |
|---|---|
| Sales employee | Sales departmental resources. |
| Finance employee | Finance departmental resources. |
| IT administrator | System administration and management. |

A Sales employee does not need administrative privileges or access to confidential Finance files to perform their daily tasks.

### Benefits of Least Privilege

- Prevents unnecessary access to sensitive information.
- Reduces the risk of accidental system changes.
- Limits the damage caused by compromised user accounts.

> ⚡ Users should only have the access they need to perform their jobs.

## 🧠 Managing Local Users and Groups

Windows provides several tools that allow administrators to create, modify and manage local user accounts and groups.

### Management Tools

| Tool | Description |
|---|---|
| Computer Management | Graphical tool for managing local users and groups. |
| Command Prompt | Allows administrators to manage users and groups using commands. |
| PowerShell | Allows administrators to manage and automate administrative tasks using commands and scripts. |

### Local Users and Groups Console

The **Local Users and Groups** console can be accessed through Computer Management or by executing: `lusrmgr.msc`

The console contains two main folders:

| Folder | Description |
|---|---|
| Users | Displays the local user accounts on the computer. |
| Groups | Displays the built-in and custom local groups on the computer. |

### Common Administrative Tasks

- Create and delete user accounts.
- Enable and disable user accounts.
- Reset user passwords.
- Create and delete custom groups.
- Add and remove users from groups.

> ⚡ Administrators can manage local users and groups through graphical or command-line tools.

## 📌 Key Concepts to Remember

- Local user accounts are created and managed on individual Windows computers.
- Administrators can manage the system, while standard users have limited access.
- Local groups simplify the management of user permissions.
- Built-in groups are provided by Windows, while custom groups are created by administrators.
- Group-based access control allows permissions to be managed according to job roles and responsibilities.
- The principle of least privilege ensures users receive only the access they need.
- Local users and groups can be managed using Computer Management, Command Prompt or PowerShell.

## 🔐 Security Relevance

Proper management of local users and groups helps prevent unauthorised access to computers and network resources.

Administrators should:

- Create individual user accounts for employees.
- Assign permissions to groups rather than individual users whenever possible.
- Follow the principle of least privilege.
- Limit the use of Administrator accounts.
- Regularly review group memberships.
- Disable accounts that are no longer required.

> ⚡ Effective user and group management ensures that the right users have the right level of access.