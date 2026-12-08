# File Sharing and Server Message Block (SMB)

**Network Applications | Solent University**

## 🎯 Objective

- Understand the purpose of network file sharing.
- Understand the SMB protocol.
- Understand how computers access shared resources.
- Understand UNC paths and mapped network drives.
- Identify the tools used to manage shared folders.

## 🧠 Network File Sharing

**Network file sharing** allows users to access files and folders stored on another computer across a network.

Instead of transferring copies of files between computers, users can access files directly from a shared location.

### File Sharing in a Home Network

📋 **Practical Example:** 
Consider two Windows computers connected to the same home router.

PC02 contains a folder called `Documents`. By default, this folder is not available to users on PC01 across the network.

By sharing the folder, authorised users on PC01 can access its contents without physically using PC02.

- The files remain stored on PC02.
- PC01 can access and modify the files, depending on its user's permissions.
- PC02 must remain available (ON) for PC01 to access the shared folder.

![File sharing in a home LAN.](../Images/05-home-lan-file-sharing.png)

### Sharing a Folder in Windows

Windows allows users to share folders through the Sharing tab in the folder's properties.

To access these settings: **Right-click the folder → Properties → Sharing**

![Folder Sharing Properties](../Images/05-folder-sharing-properties.png)

### File Sharing Requirements

- Both computers must be able to communicate across the network.
- The folder must be shared.
- The firewall must allow SMB communication.
- The user must have the required credentials and the appropriate permissions.

### File Sharing in a Business Environment

The same concept applies to organisations, where a dedicated file server can provide centralised file storage. Instead of each employee keeping separate copies of the same documents, they can access and work with files stored in a common shared folder.

This allows organisations to:

- Store files centrally.
- Allow employees to collaborate.
- Simplify backup and recovery.
- Manage access to shared resources.

> ⚡ File sharing does not require Windows Server. An ordinary Windows computer can also act as a file server by hosting shared resources.

## 🧠 Server Message Block (SMB)

**Server Message Block (SMB)** is a network protocol that allows computers to access shared files, folders and printers across a network.

⚡Modern Windows SMB communication normally uses TCP port 445.

### SMB Client and Server

In our home network example, PC01 acts as the SMB client, while PC02 acts as the SMB server.

| Component | Description |
|---|---|
| SMB Client (PC01) | Requests access to the shared folder. |
| SMB Server (PC02) | Hosts the shared folder and responds to requests. |

SMB provides a common set of rules that both computers understand when communicating across the network.
A computer can act as both an SMB client and an SMB server.

![How does SMB work?](../Images/05-how-SMB-works.png)

### SMB Versions

| Version | Description |
|---|---|
| SMB 1.0 | Older version with known security weaknesses. |
| SMB 2.x | Improved performance and efficiency. |
| SMB 3.x | Further performance and security improvements, including support for encryption. |

> ⚡ SMB 1.0 should remain disabled because of its security weaknesses.
> ⚡ SMB is not exclusive to Windows. It is a network protocol that can be implemented by different operating systems, including Windows, Linux, macOS, Android and iOS.

### SMB and Windows Firewall

For SMB communication to work, the firewall must allow the required network traffic.

If Windows Firewall on PC02 blocks incoming TCP port 445, PC01 cannot access the shared folder.

However, other network protocols may continue to work. For example, PC01 can still successfully ping PC02 if ICMP traffic is allowed, because ping and SMB use different protocols.

Allowing SMB traffic does not automatically grant access to shared resources. Users must still be authenticated and have the appropriate permissions.

> ⚡ Blocking a specific network protocol does not necessarily prevent other types of network communication.
> ⚡ File sharing makes a resource available, while SMB provides the communication mechanism to access it.

## 🧠 Universal Naming Convention (UNC)

A **Universal Naming Convention (UNC) path** identifies the network location of a shared resource.

### UNC Path Structure

`\\ComputerName\ShareName`

📋 **Practical Example:**

Using our home network, PC01 can access the Documents folder hosted on PC02 by entering the following path in File Explorer: `\\PC02\Documents`

| Component | Description |
|---|---|
| `\\` | Identifies a UNC network path. |
| `PC02` | Name of the computer hosting the resource. |
| `Documents` | Name of the shared folder. |

Alternatively, the IP address of PC02 instead of its computer name: `\\192.168.1.20\Documents`

### Local Paths vs Network (UNC) Paths

| Local Path | Network Path |
|---|---|
| `C:\Documents` | `\\PC02\Documents` |
| Accessed directly on PC02. | Accessed across the network using SMB. |
| Uses the folder's actual location. | Uses the configured share name. |

Both paths refer to the same folder in this example.

>⚡ A share name does not have to match the actual folder name. UNC paths use the configured share name.

## 🧠 Mapping a Network Drive

A **mapped network drive** assigns a drive letter to a shared network folder, providing a shortcut for easy access through File Explorer.

The drive letter exists on the local computer, while the files remain stored on the remote computer.

📋 **Practical Example:**

Using our home network example, PC01 can map the `Documents` folder hosted on PC02 to the drive letter `Z:`.

| Access Method | Path |
|---|---|
| UNC Path | `\\PC02\Documents` |
| Mapped Network Drive | `Z:\` |

Both paths provide access to the same shared folder.

### Mapping a Network Drive in Windows

Navigate to: File Explorer → This PC → Map network drive

Select an available drive letter and enter the UNC path of the shared folder.

Once connected, the mapped drive appears alongside the local drives in File Explorer.

![Mapping a network drive through Windows File Explorer.](../Images/05-map-network-drive.png)

### Mapping Network Drives in a Business Environment

Organisations can assign different drive letters to departmental shared folders.

| Department | UNC Path | Mapped Drive |
|---|---|---|
| Sales | `\\SERVER01\Sales` | `S:` |
| Marketing | `\\SERVER01\Marketing` | `M:` |
| Finance | `\\SERVER01\Finance` | `F:` |

This allows employees to access their departmental folders directly from File Explorer without remembering the UNC paths.

>⚡ Mapping a network drive does not create a new physical drive or copy the files to the local computer. The files remain stored on PC02, which must remain available.

## 🧠 Managing Shared Folders

Windows provides a management tool called **Shared Folders**, which allows administrators to monitor and manage shared resources from a central location.

The console can be opened by pressing `Windows + R` and executing: `fsmgmt.msc`

### Shared Folders Console

| Section | Description |
|---|---|
| Shares | Displays which folders and resources are shared. |
| Sessions | Displays which users are currently connected. |
| Open Files | Displays which files are currently open by network users. |

![Managing shared resources through the Shared Folders console.](../Images/05-shared-folders-console.png)

Administrators can also stop sharing folders, disconnect users and close remotely opened files.

> ⚡ The Shared Folders console displays current sharing activity rather than a historical record of file access.

## 📌 Key Concepts to Remember

- File sharing makes resources available across a network.
- SMB provides the communication mechanism to access shared resources.
- A computer can act as both an SMB client and an SMB server.
- Modern Windows SMB normally uses TCP port 445.
- UNC paths identify the network location of shared resources.
- Mapped network drives provide convenient access to shared folders.
- The Shared Folders console allows administrators to monitor and manage shared resources.

## 🔐 Security Relevance

Administrators should:

- Share only the folders that users need.
- Restrict access to authorised users.
- Allow SMB traffic only where required.
- Keep SMB 1.0 disabled.
- Avoid exposing SMB directly to the public Internet.
- Regularly review shared resources.