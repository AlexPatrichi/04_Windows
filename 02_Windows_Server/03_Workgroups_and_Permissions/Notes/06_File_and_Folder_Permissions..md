# File and Folder Permissions

**Network Applications | Solent University**

## 🎯 Objective

- Understand the purpose of file and folder permissions.
- Understand the difference between Share and NTFS permissions.
- Understand how permission inheritance works.
- Understand the benefits of group-based permissions.
- Understand how effective access is determined.

## 🧠 File and Folder Permissions

**File and folder permissions** are rules that determine who can access files and folders and what actions they are allowed to perform.

Different users can have different levels of access to the same resource.

📋 **Practical Example:**

Consider two users accessing the same shared Documents folder.

| Action | John | Sarah |
|---|---|---|
| Read files | Allowed | Allowed |
| Create files | Allowed | Not allowed |
| Modify files | Allowed | Not allowed |
| Delete files | Allowed | Not allowed |

Both users can access the same folder, but their permissions determine what they can do with its contents.

### Permissions in Windows

Windows provides two main types of file and folder permissions:

- **Share Permissions:** Control access to shared folders across the network.
- **NTFS Permissions:** Control access to files and folders both locally and across the network.

> ⚡ Successful authentication does not automatically grant access to a resource. Users must also have the appropriate permissions.

## 🧠 Share Permissions

**Share permissions** control what users are allowed to do when accessing a shared folder across the network.

Windows provides three levels of share permissions:

| Permission | Description |
|---|---|
| Read | Allows users to view folders and read files. |
| Change | Allows users to read, create, modify and delete files and folders. |
| Full Control | Includes Change permissions and allows users to change permissions, subject to NTFS permissions and privileges. |

### Configuring Share Permissions

Share permissions can be configured through the folder's properties.

Navigate to: 
**Right-click the folder → Properties → Sharing → Advanced Sharing → Permissions**

![Configuring share permissions in Windows.](../Images/06-share-permissions.png)

Administrators can add individual users or groups and assign the appropriate permissions.

### When Do Share Permissions Apply?

📋 **Practical Example:**

Using home network example, PC02 hosts the `Documents` folder.

| Access Method | Share Permissions Apply? |
|---|---|
| Network access (`\\PC02\Documents`) | Yes |
| Mapped network drive (`Z:\`) | Yes |
| Local access (`C:\Documents`) | No |

When a user accesses the folder directly on PC02, share permissions do not apply. Local access is controlled by NTFS permissions.

> ⚡ Share permissions apply only when accessing a resource through a network share, not direct local access to files and folders.

## 🧠 NTFS Permissions

**NTFS (New Technology File System)** is a file system used by Windows to organise and store files and folders.

NTFS allows administrators to control who can access individual files and folders and what actions they are allowed to perform.

Unlike share permissions, **NTFS permissions apply to both local and network access**.

### Standard NTFS Permissions

| Permission | Description |
|---|---|
| Read | Allows users to read files and view folder contents. |
| Write | Allows users to create files and folders and write data. |
| Read & Execute | Allows users to read files and run applications. |
| List Folder Contents | Allows users to view the contents of a folder. |
| Modify | Allows users to read, create, modify and delete files and folders. |
| Full Control | Includes Modify permissions and allows users to change permissions and take ownership. |

### Configuring NTFS Permissions

NTFS permissions can be configured through the folder's properties.

Navigate to: **Right-click the folder → Properties → Security**

![Configuring NTFS permissions in Windows.](../Images/06-ntfs-permissions.png)

Administrators can assign NTFS permissions to individual users or groups.

### When Do NTFS Permissions Apply?

| Access Method | NTFS Permissions Apply? |
|---|---|
| Network access (`\\PC02\Documents`) | Yes |
| Mapped network drive (`Z:\`) | Yes |
| Direct local access on PC02 (`C:\Documents`) | Yes |

> ⚡ A folder does not need to be shared to have NTFS permissions. 
> ⚡ Sharing a folder does not remove or replace its existing NTFS permissions.

## 🧠 Permission Inheritance

**Permission inheritance** is a mechanism that allows files and subfolders to automatically receive permissions from their parent folder.

📋 **Practical Example:**

Consider a Sales folder containing several files and subfolders.

If the Sales group is assigned Modify permissions on the parent folder, its files and subfolders automatically receive these permissions when inheritance is enabled.

### Inherited vs Explicit Permissions

| Permission Type | Description |
|---|---|
| Inherited | Permissions received from a parent folder. |
| Explicit | Permissions assigned directly to a file or folder. |

### Benefits of Permission Inheritance

- Simplifies permission management.
- Maintains consistent permissions across files and folders.
- Reduces administrative workload and configuration errors.

> ⚡ When inheritable permissions are changed on a parent folder, the inherited permissions on its files and subfolders are automatically updated, provided inheritance remains enabled.

## 🧠 Group-Based Permissions

**Group-based permissions** allow administrators to assign permissions to groups rather than individual user accounts.

Both Share and NTFS permissions can be assigned to groups.

📋 **Practical Example:**

| Group | Resource | NTFS Permission |
|---|---|---|
| Sales | Sales folder | Modify |
| Marketing | Marketing folder | Modify |
| Finance | Finance folder | Modify |

When an employee joins or changes departments, administrators can update their group membership without modifying the folder permissions.

### Benefits of Group-Based Permissions

- Simplifies permission management.
- Reduces configuration errors.
- Supports the Principle of Least Privilege.

> ⚡ Assign permissions to groups and manage users through group membership rather than assigning permissions individually.

## 🧠 Effective Access

**Effective access** determines what a user is actually allowed to do after all applicable permissions have been evaluated.

When accessing a shared folder across the network, **both Share and NTFS permissions must allow the requested action.**

### Combining Share and NTFS Permissions

📋 **Practical Example:**

Consider a user accessing the Sales folder on SERVER01.

| Share Permission | NTFS Permission | Effective Access |
|---|---|---|
| Read | Modify | Read |
| Full Control | Read | Read |
| Full Control | Modify | Modify |
| Change | Full Control | Change |
| Full Control | Full Control | Full Control |

> ⚡ The more restrictive permission determines the resulting access.

### Local vs Network Access

| Access Method | Permissions Applied |
|---|---|
| Direct local access | NTFS permissions only. |
| Network access | Both Share and NTFS permissions. |

> ⚡ Share and NTFS permissions do not override each other. When accessing a shared folder across the network, both permission layers must allow the requested action.

## 📌 Key Concepts to Remember

- Permissions determine who can access a resource and what actions they can perform.
- Share permissions apply when accessing resources through a network share.
- NTFS permissions apply to both local and network access.
- Permission inheritance allows files and subfolders to receive permissions from their parent folder.
- Group-based permissions simplify access management.
- When accessing shared resources across the network, both Share and NTFS permissions must allow the requested action.

## 🔐 Security Relevance

Administrators should:

- Grant users only the permissions required to perform their tasks.
- Assign permissions to groups rather than individual users.
- Use permission inheritance to maintain consistent access control.
- Restrict access to sensitive files and folders.
- Verify effective access to ensure permissions work as intended.
- Regularly review permissions and group membership.