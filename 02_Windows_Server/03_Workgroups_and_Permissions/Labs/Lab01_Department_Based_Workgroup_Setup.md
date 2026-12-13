# Lab 01 Department-Based Workgroup Setup

**Network Applications | Solent University**

## 🎯 Objective

- Configure Windows Server 2019 in a workgroup environment
- Create local users and groups for the IT, Finance and HR departments
- Organise access to departmental resources.


## 🧪 Lab Implementation

### Task: 
You are the System Administrator of a company. The company has three departments:

• IT Department — responsible for network and server infrastructure
• Finance Department — manages financial records and accounts
• HR Department — manages employee data and records

Your task is to configure Windows Server 2019 with proper departmental structure.

### Configuration Item:
Server Name:          SERVER01
Operating System:     Windows Server 2019
Network Type:         Workgroup
Workgroup Name:       COMPANY
Departments:       	  IT, Finance and HR
Lab Users:            6 users 

---

### Part 1: Configure Workgroup

#### Step 1: Open System Properties 

- Press `Windows + R` to open the Run dialog. 
> Alternatively, search for Run in the Windows search bar.
- Enter the command `sysdm.cpl`.
- Click **OK** or press Enter to open System Properties. 

Run `sysdm.cpl` command and open System Properties.

![Opening System Properties using the Run dialog.](../Images/Lab01-run-dialog.png)

#### Step 2: Change the Computer Name and Workgroup

⚡ In System Properties we can configure the computer name, domain and workgroup settings.

In **System Properties**, select the Computer Name tab:

- Click Change.
- Enter `SERVER01` as the computer name.
- Under Member of, select Workgroup.
- Enter `COMPANY` as the workgroup name.
- Click OK to apply the changes.

A restart is required for the workgroup change to take effect.

![Configuring the SERVER01 name and COMPANY workgroup.](../Images/Lab01-server-and-workgroup-name-configuration.png)

---

### Part 2: Access Local Users and Groups

#### Step 1: Open Local User Management (Computer Management) 

⚡Computer Management provides tools for managing local users, groups, storage and system resources.

- Open Run dialog again. 
- Enter the command `compmgmt.msc`.
> Alternatively, search for computer management.
- Click OK or press Enter to open Computer Management.

#### Step 2: Navigate to Local Users and Groups

Here we have two folders: 
• Users — Used to create and manage local user accounts.
• Groups — Used to organise users and manage their access permissions.

Industry best practice: Permissions are always assigned to Groups, not individuals.

![Navigate to Local Users and Groups.](../Images/Lab01-navigate-to-local-users-and-groups.png)

---

### Part 3: Create Departmental Groups

Industry best practice: Creating groups before user accounts simplifies user organisation and permission management.

#### Step 1: Open Local Groups

In Computer Management, navigate to: System Tools → Local Users and Groups → Groups.
Right-click Groups and select **New Group**.

#### Step 2: Create Departmental Groups

In the New Group window, enter the group name and description.

| Group Name | Description |
|---|---|
| IT | Responsible for network and server infrastructure. |
| Finance | Manages financial records and accounts. |
| HR | Manages employee data and records. |

Click **Create** and repeat the process for each department.

![Creating a local departmental group.](../Images/Lab01-create-new-group.png)

#### Step 3: Verify Group Creation

Return to the Groups folder and verify that the IT, Finance and HR groups have been created.

![Verify Group Creation.](../Images/Lab01-verify-group-creation.png)

---

### Part 4: Create Users Per Department

#### Step 1: Open Local Users

In Computer Management, navigate to: System Tools → Local Users and Groups → Users.
Right-click Users and select **New User**.

#### Step 2: Create Local User Accounts

In the New User window, enter the username, full name, description and password.

Create two users for each department using the following proposed usernames:
| Username | Full Name | Description |
|---|---|---|
| it_user01 | IT User 01 | IT Department |
| it_user02 | IT User 02 | IT Department |
| finance_user01 | Finance User 01 | Finance Department |
| finance_user02 | Finance User 02 | Finance Department |
| hr_user01 | HR User 01 | HR Department |
| hr_user02 | HR User 02 | HR Department |

Select User must change password at next logon and click **Create**.
Repeat the process for all six users.

![Create Users Per Department.](../Images/Lab01-create-users-per-department.png)

---

### Part 5: Add Users to Their Department Groups

⚡ Group membership allows users to inherit permissions assigned to their department, simplifying access management.

#### Step 1: Open Group Properties

In Computer Management, navigate back to: System Tools → Local Users and Groups → Groups.
Right-click the IT group and select **Properties**.
 
#### Step 2: Add Users to the Group
- Click Add.
- Enter the usernames it_user1
- Click Check Names to verify that the account exist.
- Click OK to confirm.
- Click Apply and OK to save the changes.

Repeat the process for the it_user2, in IT department.
Repeat the process for the Finance and HR groups.

![Adding users to their respective departmental groups.](../Images/Lab01-add-users-to-groups.png)

#### Step 3: Verify Group Membership

Open the properties of each departmental group and verify that the correct users have been assigned.

![Verifying user membership in departmental groups.](../Images/Lab01-verify-group-membership.png)

---

### Part 6: Verify Group Membership via Command Prompt

⚡ Command Prompt allows administrators to verify local users, groups and group membership without using the graphical interface.

#### Step 1: Open Command Prompt

- Press `Windows + R` to open the Run dialog.
- Enter `cmd`.
- Click OK or press Enter.

#### Step 2: Display Local Groups

Run the following command: `net localgroup`

This command displays all local groups on the server, including the newly created IT, Finance and HR groups.

#### Step 3: Verify Departmental Group Membership

Run the following commands:
- `net localgroup IT`
- `net localgroup Finance`
- `net localgroup HR`

![Verifying departmental group membership using Command Prompt.](../Images/Lab01-verify-it-group-membership-cmd.png)

---

### Part 7: Login Authentication Test

#### Step 1: Check the Windows Sign-in Screen

- Press `Windows + L` to lock the server.
- Verify that the newly created local user accounts appear on the sign-in screen.

![Verifying local user accounts on the Windows Server sign-in screen.](../Images/Lab01-verify-local-user-accounts.png)

#### Observations:
- All six departmental user accounts are visible on the Windows sign-in screen.
- Each department is represented by two user accounts.
- Employees have separate accounts based on their job roles.
- The Administrator account remains separate from the departmental accounts.

During this login, Windows performs the following process:
1. Checks the SAM database for the username.
2. Verifies the NTLM password hash.
3. Identifies group membership (IT_Dept).
4. Creates an Access Token containing the user's SID and group memberships.
5. Grants access to resources permitted for that group. 

## 🧰 Tools Used

| Tool | Purpose |
|---|---|
| Hyper-V | Hosts the Windows Server virtual machine. |
| Windows Server 2019 | Provides the server operating system. |
| System Properties (`sysdm.cpl`) | Configures the server name and workgroup. |
| Computer Management (`compmgmt.msc`) | Creates and manages local users and groups. |
| Command Prompt (`cmd`) | Verifies local groups and group membership. |

## 🔐 Security Relevance

- Individual user accounts provide separate identities for employees.
- Departmental groups simplify access control and permission management.
- Group-based permissions help implement the principle of least privilege.
- Requiring users to change their password at the first logon improves password security.
- Separating administrative and standard user accounts reduces unnecessary administrative privileges.

## 📌 Lessons Learned

- How to configure a Windows Server in a workgroup environment.
- How local users and groups are managed without Active Directory.
- How to create and organise user accounts according to departmental roles.
- How group membership simplifies permission management.
- How to verify local groups and their members using Command Prompt.
- The difference between local account management and centralised domain management.