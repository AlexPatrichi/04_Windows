# Lab 02: Remote Desktop Access and Troubleshooting

**Network Applications | Solent University**

## 🎯 Objective

- Enable and configure Remote Desktop on Windows Server 2019.
- Manage remote access using local users and groups.
- Understand the role of Windows Firewall in remote connections.
- Test authorised and unauthorised Remote Desktop access.
- Identify and troubleshoot common connection and authentication issues.

## 🧪 Lab Implementation

### Task:

As the System Administrator, you are required to configure remote access to Windows Server 2019, allowing authorised users to connect to the server remotely.

Remote access must be controlled to prevent unauthorised users from accessing the server. The administrator must also be able to identify and resolve common Remote Desktop connection issues.

---

### Part 1: Configure Remote Desktop Users

⚡ The Remote Desktop Users group controls who is authorised to connect remotely.
Allows authorised users to connect to the server remotely without granting them administrator privileges.

#### Step 1:  Open Local Groups

In Computer Management, navigate to: System Tools → Local Users and Groups → Groups.

Locate the Remote Desktop Users group.

![Locating the Remote Desktop Users group.](../Images/Lab02-remote-desktop-users-group.png)

#### Step 2: Add a User to Remote Desktop Users

- Right-click Remote Desktop Users and select Properties.
- Click Add.
- Enter the username `it_user1`.
- Click Check Names to verify the account.
- Click OK to confirm.
- Click Apply and OK to save the changes.

![Adding a local user to the Remote Desktop Users group.](../Images/Lab02-add-remote-desktop-user.png)

#### Step 3: Verify Group Membership

Open the Remote Desktop Users group properties and verify that the user has been added successfully.

![Verifying Remote Desktop Users group membership.](../Images/Lab02-verify-remote-desktop-membership.png)

**Important:** Adding a user to this group grants remote access permission under the default logon policy, but Remote Desktop must also be enabled for the connection to work.

---

### Part 2: Enable Remote Desktop

⚡Remote Desktop Settings - Controls whether the server accepts remote connections.

Remote Desktop Protocol (RDP) allows users to connect to and interact with a remote computer through a graphical interface.

#### Step 1: Open Remote Desktop Settings

- Press Windows + R to open the Run dialog.
- Enter sysdm.cpl.
- Click OK or press Enter.
- Select the Remote tab.

#### Step 2: Enable Remote Desktop

Under the Remote Desktop section:
- Select Allow remote connections to this computer.
- Keep Network Level Authentication (NLA) enabled.
- Click Apply and OK.

⚡ Network Level Authentication (NLA) requires users to authenticate before establishing a full Remote Desktop session.

![Enabling Remote Desktop with Network Level Authentication.](../Images/Lab02-enable-remote-desktop.png)

---

### Part 3: Test Remote Desktop Connection

⚡ Remote Desktop Connection allows authorised users to access and interact with the server from another computer over the network.

#### Step 1: Identify the Server IP Address

On Windows Server, open Command Prompt and run: `ipconfig`

Identify the IPv4 address of the server's network adapter. This address will be used to establish the remote connection.

![Identifying the server IPv4 address.](../Images/Lab02-server-ip-address.png)

#### Step 2: Open Remote Desktop Connection

On the Windows Server 2025 virtual machine:

- Press Windows + R to open the Run dialog.
- Enter the command `mstsc`.
- Click OK or press Enter.

⚡ The `mstsc` command opens the Windows Remote Desktop Connection application.

![Opening Remote Desktop Connection on Windows Server 2025.](../Images/Lab02-open-remote-desktop-connection.png)

#### Step 3: Connect to the Server

In the Remote Desktop Connection window:

- Enter the server's IPv4 address in the Computer field.
- Click Connect.
- Enter the username `SERVER01\IT_User1`.
- Enter the user's password `P@ssword123`.
- Click OK.

![Connecting to SERVER01 using Remote Desktop Connection.](../Images/Lab02-remote-desktop-connection.png)

#### Step 4: Resolve the Authentication Error

During the Remote Desktop connection attempt, an authentication error occurred. One possible cause was that the user account was configured with `User must change password at next logon` during account creation.

⚡ Network Level Authentication (NLA) requires the user to authenticate before establishing a Remote Desktop session. The initial password change requirement can prevent this process from completing.

**Troubleshooting:**

- Return to Windows Server 2019.
- Attempt to sign in locally using the `IT_User1` account.
- Enter the initial password.
- Windows rejects the password and prevents the user from signing in.

**Solution:**

- Sign in using the Administrator account.
- Open Command Prompt as Administrator.
- Verify the user account using: `net user IT_User1`
- Confirm that the account is active and belongs to the Remote Desktop Users group.
- Reset the user's password using: `net user IT_User1 *`
- Enter and confirm a new password `P@ssworrd123-1`.

![Resetting the user's password using Command Prompt.](../Images/Lab02-reset-user-password.png)

⚡ The asterisk (*) allows the administrator to enter a new password without displaying it on the screen.

- Switch to the `IT_User1` account.
- Sign in locally using the new password.

![Verifying local user authentication.](../Images/Lab02-verify-local-login.png)

Return to Windows Server 2025 and retry the Remote Desktop connection using the new password.

#### Step 5: Verify the Remote Desktop Connection

After resolving the authentication issue, return to Windows Server 2025 and establish a Remote Desktop connection using the new password.

Open Command Prompt inside the remote session and run: `whoami`

![Successful Remote Desktop connection from Windows Server 2025 to Windows Server 2019.](../Images/Lab02-verify-remote-desktop-session.png)

**Observations:**

- Windows Server 2025 successfully connects to Windows Server 2019 using the IP address `10.10.10.10`.
- The `whoami` command confirms that the remote session is running under the `server01\it_user1` account.
- The original Hyper-V console connection was disconnected when the remote session was established.

⚡ Remote Desktop allows users to access and operate another computer over a network without being physically present.

#### Step 6: Disconnect the Remote Desktop Session

- Locate the Remote Desktop connection bar at the top of the screen (10.10.10.10).
- Click the `X` button to close the connection.
- Confirm the disconnection if prompted.
- Return to the Windows Server 2025 desktop.

![Disconnecting the Remote Desktop session.](../Images/Lab02-disconnect-remote-desktop.png)

⚡ Disconnecting a Remote Desktop session does not sign the user out. The session remains active on the remote server, allowing the user to reconnect later.

## 🧰 Tools Used

| Tool | Purpose |
|---|---|
| Hyper-V | Run and manage virtual machines. |
| Computer Management | Manage local users and groups. |
| System Properties (`sysdm.cpl`) | Configure Remote Desktop settings. |
| Remote Desktop Connection (`mstsc`) | Establish remote connections. |
| Command Prompt (CMD) | Execute commands and troubleshoot authentication issues. |

**Commands Used:**

| Command | Purpose |
|---|---|
| `ipconfig` | Identify the server's IP address. |
| `net user` | Display local user accounts. |
| `net user IT_User1` | Display specific user account information. |
| `net user IT_User1 *` | Reset the user's password. |
| `runas` | Run an application under a different user account. |
| `whoami` | Identify the currently authenticated user. |

## 🔐 Security Relevance

- The Remote Desktop Users group allows authorised users to connect remotely without granting administrator privileges.
- Network Level Authentication (NLA) requires users to authenticate before establishing a full remote session.
- Strong passwords help protect user accounts against unauthorised access.
- Administrators should only grant remote access to users who require it.
- Signing out after completing remote work helps prevent unnecessary open sessions.

## 📌 Lessons Learned

- How to enable and configure Remote Desktop on Windows Server.
- How to grant remote access using local groups.
- How to establish a remote connection between two virtual machines.
- How to investigate and resolve authentication errors.
- How to reset and verify user credentials using Command Prompt.
- How to verify the identity of a remotely connected user.
- The difference between disconnecting and signing out of a remote session.
