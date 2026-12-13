# Lab 03: Local Security Policies

**Network Applications | Solent University**

## 🎯 Objective

- Understand the purpose of Local Security Policy.
- Configure password policies.
- Configure account lockout policies.
- Understand user rights and permissions.
- Configure security auditing.
- Test and verify security policy settings.

## 🧪 Lab Implementation

### Task:

As the System Administrator, you are required to configure local security policies on Windows Server 2019 to improve account security and protect the server against unauthorised access.

### Part 1: Explore Local Security Policy

⚡ Local Security Policy allows administrators to configure security rules that control user authentication, account security and access to the local computer.

#### Step 1: Open Local Security Policy

On Windows Server 2019, sign in as Administrator.

- Press Windows + R to open the Run dialog.
- Enter the command `secpol.msc`.
- Click OK or press Enter.

![Opening Local Security Policy.](../Images/Lab03-open-local-security-policy.png)

#### Step 2: Explore Security Policy Categories

In the Local Security Policy window, locate the following categories:

| Category | Purpose |
|---|---|
| Account Policies | Controls password and account lockout rules. |
| Local Policies | Controls user rights, auditing and security settings. |
| Windows Defender Firewall with Advanced Security | Controls incoming and outgoing network traffic. |

![Exploring Local Security Policy categories.](../Images/Lab03-security-policy-categories.png)

---

### Part 2: Configure Password Policy

⚡ Password Policy defines the rules that users must follow when creating or changing their passwords.

#### Step 1: Access Password Policy

In Local Security Policy, navigate to: Account Policies → Password Policy.

![Accessing Password Policy.](../Images/Lab03-password-policy.png)

#### Step 2: Understand Password Policy Settings

| Policy | Description |
|---|---|
| Enforce password history | Prevents users from reusing previous passwords. |
| Maximum password age | Defines how long a password can be used before it expires. |
| Minimum password age | Defines how soon a user can change their password again. |
| Minimum password length | Defines the minimum number of characters required. |
| Password must meet complexity requirements | Requires passwords to follow specific complexity rules. |
| Store passwords using reversible encryption | Allows passwords to be stored using reversible encryption. This should normally remain disabled. |

![Reviewing existing password policy settings.](../Images/Lab03-default-password-policy.png)

#### Step 3: Configure Password Policy

Modify the following password policy settings:

- Enforce password history: 5 passwords.
- Maximum password age: 0 days (passwords do not expire).
- Minimum password length: 12 characters.

Keep password complexity enabled and reversible encryption disabled.

![Configured password policy settings.](../Images/Lab03-configured-password-policy.png)

⚡ Password policies help improve account security by controlling how passwords are created, changed and reused.

---

### Part 3: Configure Account Lockout Policy

⚡ Account Lockout Policy protects user accounts against repeated password guessing by temporarily locking an account after a specified number of failed login attempts.

#### Step 1: Access Account Lockout Policy

In Local Security Policy, navigate to: Account Policies → Account Lockout Policy.

![Accessing Account Lockout Policy.](../Images/Lab03-account-lockout-policy.png)

#### Step 2: Understand Account Lockout Policy Settings

| Policy | Description |
|---|---|
| Account lockout duration | Defines how long an account remains locked. |
| Account lockout threshold | Defines how many failed login attempts are allowed before the account is locked. |
| Reset account lockout counter after | Defines how long Windows waits before resetting the failed login attempt counter. |

#### Step 3: Configure Account Lockout Policy

Configure the following settings:

- Account lockout threshold:	        5 invalid login attempts
- Account lockout duration:	            5 minutes
- Reset account lockout counter after:	5 minutes

#### How it works: 

![How Account Lockout Policy Works.](../Images/Lab03-how-ALP-works.png)

⚡ After five failed login attempts, Windows locks the user account for five minutes. During this period, the user cannot sign in even with the correct password.
---

### Part 4: Configure User Rights Assignment

⚡ User Rights Assignment determines which users and groups are allowed to perform specific actions on the local computer.

#### Step 1: Access User Rights Assignment

In Local Security Policy, navigate to: Local Policies → User Rights Assignment.

![Accessing User Rights Assignment.](../Images/Lab03-user-rights-assignment.png)

#### Step 2: Understand User Rights Assignment

| Policy | Description |
|---|---|
| Allow log on locally | Determines who can sign in directly to the server. |
| Allow log on through Remote Desktop Services | Determines who can connect remotely using Remote Desktop. |
| Deny log on locally | Prevents specified users or groups from signing in locally. |
| Deny log on through Remote Desktop Services | Prevents specified users or groups from connecting remotely. |
| Shut down the system | Determines who can shut down the server. |

⚡ A deny policy takes priority over the corresponding allow policy.

#### Step 3: Explore Remote Desktop Permissions

Locate and double-click `Allow log on through Remote Desktop Services`.

Verify that the following groups are listed:

- Administrators
- Remote Desktop Users

![Verifying Remote Desktop logon permissions.](../Images/Lab03-remote-desktop-logon-policy.png)

**Observations:**

- Administrators have permission to connect remotely.
- Members of the Remote Desktop Users group have permission to connect remotely without requiring administrator privileges.
- Other standard users do not have this logon right by default.

⚡ This policy explains why we added `IT_User1` to the Remote Desktop Users group in **Lab 02**.

#### Step 4: Explore Remote Desktop Restrictions

Locate and double-click `Deny log on through Remote Desktop Services`.

![Reviewing Remote Desktop restrictions.](../Images/Lab03-deny-remote-desktop-policy.png)

**Observations:**

- No users or groups are explicitly denied remote access.
- Users must still have permission through the Allow log on through Remote Desktop Services policy.

⚡ An explicit deny policy takes priority over an allow policy.

| Allow | Deny | Remote access |
|---|---|---|
|Yes | No |	Permitted |
|No	| No | Denied |
|Yes | Yes | Denied |
|No | Yes |	Denied |

---

### Part 5: Configure Audit Policy

⚡ Audit Policy determines which security-related activities Windows records in the Security event log.

#### Step 1: Access Audit Policy

In Local Security Policy, navigate to: Local Policies → Audit Policy.

![Accessing Audit Policy.](../Images/Lab03-audit-policy.png)

#### Step 2: Understand Audit Policy Settings

| Policy | Description |
|---|---|
| Audit account logon events | Records attempts to validate user credentials. |
| Audit account management | Records changes to user accounts and groups. |
| Audit directory service access | Records access to Active Directory objects. |
| Audit logon events | Records successful and failed login attempts on the computer. |
| Audit object access | Records access to monitored resources, such as files and folders. |
| Audit policy change | Records changes to security policies. |
| Audit privilege use | Records the use of specific user privileges. |
| Audit process tracking | Records activities such as starting and ending processes. |
| Audit system events | Records security-related system activities. |

#### Step 3: Verify Current Audit Settings

Although all basic Audit Policy settings display `No auditing`, we previously observed successful and failed login events in Event Viewer during **Lab 02**.

This suggests that Windows is already recording security events through another audit configuration.

To investigate, open Command Prompt as Administrator and run: `auditpol /get /category:*`

![Verifying effective audit policy settings.](../Images/Lab03-verify-audit-settings.png)

**Observations:**

- The basic Audit Policy displays `No auditing`.
- The auditpol command reveals that several audit subcategories are enabled.
- Windows is recording security events through **advanced audit settings**.

⚡ Advanced Audit Policy provides more detailed control over which security events Windows records.

#### Step 4: Configure Advanced Audit Policy

In Local Security Policy, navigate to:

Advanced Audit Policy Configuration → System Audit Policies.

Configure the following audit policies:

| Category | Policy | Setting |
|---|---|---|
| Logon/Logoff | Audit Logon | Success and Failure |
| Logon/Logoff | Audit Logoff | Success |
| Account Management | Audit User Account Management | Success and Failure |
| Account Management | Audit Security Group Management | Success |
| Policy Change | Audit Audit Policy Change | Success and Failure |

For each policy:

- Double-click the policy.
- Select Configure the following audit events.
- Enable the required audit options.
- Click Apply and OK.

![Configured logon and logoff auditing.](../Images/Lab03-configure-audit-logon.png)

![Configured account management auditing.](../Images/Lab03-audit-account-management.png)

![Configured policy change auditing.](../Images/Lab03-audit-policy-change.png)

⚡ Auditing allows administrators to monitor security-related activities and investigate suspicious behaviour or authentication problems.

These five policies will help us monitor:

- Successful and failed login attempts.
- User logouts.
- Password changes and account lockouts.
- User account creation and deletion.
- Group membership changes.
- Changes to audit policies.

---

### Part 6: Test and Verify Security Policies

⚡ Configuring security policies is not enough. Administrators must also test and verify that the policies work as intended.

#### Step 1: Verify the Configured Policies

On Windows Server 2019, open Command Prompt as Administrator and run: `net accounts`

This command displays the current password and account lockout policy settings.

![Verifying password and account lockout policies.](../Images/Lab03-verify-account-policies.png)

Next, run: `auditpol /get /category:*`

Verify that the configured audit policies are enabled.

![Verifying advanced audit policy settings.](../Images/Lab03-verify-advanced-audit-policies.png)


#### Step 2: Test Password Policy

⚡ In **Lab 01**, we created local user accounts using Computer Management (GUI). In this exercise, we use Command Prompt (CLI) to create a temporary user account called `Security_Test`.

To verify that the password policy is enforced, attempt to create a temporary user account using: `net user Security_Test * /add`

⚡ The `net user` command manages local user accounts. `Security_Test` specifies the username, the `/add` parameter creates a new user account, while the asterisk (*) prompts the administrator to enter and confirm a password without displaying it on the screen.

This allows us to test the configured security policies without affecting our existing departmental user accounts.

Enter a password containing fewer than 12 characters.

![Testing minimum password length requirements.](../Images/Lab03-password-policy-test.png)

**Observations:**

- Windows rejected the password because it did not meet the configured password policy requirements.
- The password `Test123!` contained only eight characters, while the minimum password length was set to 12 characters.
- The configured password policy is being enforced successfully.

⚡ Password policies are enforced when user accounts are created or passwords are changed.

#### Step 3: Create the Test User Account

After confirming that Windows rejects passwords that do not meet the configured password policy, repeat the account creation command: `net user Security_Test * /add`

This time, enter and confirm a password that meets the configured requirements:

- Minimum length of 12 characters.
- Meets Windows password complexity requirements.

![Creating a local user account with a compliant password.](../Images/Lab03-create-security-test-user.png)

Verify that the user account has been created successfully by running: `net user Security_Test`

![Verifying the newly created test user account.](../Images/Lab03-verify-security-test-user.png)

**Observations:**

- Windows accepted `Security+Test123` password that meets the configured security requirements.
- The Security_Test user account was created successfully.
- The net user command confirms that the account exists and is active.

⚡ The temporary user account will be used to test the account lockout and audit policies without affecting our existing departmental users.

#### Step 4: Test Account Lockout Policy

Use the temporary `Security_Test` account to verify that the user's credentials are valid and that the configured account lockout policy is enforced.

**1. Verify that the correct password works**

Run the following command: `runas /user:SERVER01\Security_Test cmd`

- Enter the correct password.
- In the newly opened Command Prompt window, run `whoami`.
- Verify that the output displays `server01\security_test`.

![Verifying the test user's identity and credentials.](../Images/Lab03-verify-test-user-authentication.png)

⚡ The `runas` command allows us to run an application under a different user account, while `whoami` confirms the identity of the current user.

Close the newly opened Command Prompt window and return to the Administrator Command Prompt.

**2. Perform five consecutive failed login attempts**

Run the following command five times: `runas /user:SERVER01\Security_Test cmd`

- Deliberately enter an incorrect password each time.
- Complete all five attempts within five minutes.
- Observe the error messages returned by Windows.

![Performing five failed login attempts.](../Images/Lab03-failed-login-attempts.png)

Windows error codes:
- Failed attempt 1-6: 1326 — The username or password is incorrect.
- Attempt 6: 1909 — The account is currently locked out and may not be logged on to.

**3. Verify automatic account unlock**

- Wait for the configured account lockout duration of five minutes.
- Run the following command:

`runas /user:SERVER01\Security_Test cmd`

- Enter the correct password.
- Verify that a new Command Prompt window opens.
- Run `whoami` to confirm the user's identity.

![Verifying automatic account unlock.](../Images/Lab03-verify-account-unlock.png)

**Observations:**

- Windows rejected five consecutive incorrect passwords with error 1326.
- The subsequent authentication attempt returned error 1909, confirming that the account was locked.
- After the lockout period, the user was able to authenticate successfully using the correct password.
- The configured account lockout policy was successfully enforced.

⚡ The account lockout duration determines how long an account remains locked before Windows automatically unlocks it.

#### Step 4: Verify Security Events in Event Viewer

⚡ Event Viewer allows administrators to monitor security-related activities and investigate authentication failures, account lockouts and other security events.

On Windows Server 2019:

- Press Windows + R to open the Run dialog.
- Enter `eventvwr.msc`.
- Click OK or press Enter.
- Navigate to Windows Logs → Security.
- Select Filter Current Log.

Enter the following Event IDs in the filter field: `4624, 4625, 4720, 4740`

**Observations:**

- Event ID 4720 records the creation of the Security_Test account.
- Event ID 4624 confirms successful user authentication.
- Event ID 4625 records failed authentication attempts.
- Event ID 4740 confirms that the user account was locked after repeated failed login attempts.

⚡ The configured audit policies successfully recorded the security activities performed during our practical tests.

⚡ Security event logs allow administrators to investigate authentication problems, identify suspicious activities and verify that security policies are being enforced.

![Filtering security events.](../Images/Lab03-filter-security-events.png)

Locate the events associated with the `Security_Test` account and examine their details.

## 🧰 Tools Used

| Tool | Purpose |
|---|---|
| Hyper-V | Run and manage the Windows Server 2019 virtual machine. |
| Local Security Policy (`secpol.msc`) | Configure local security policies. |
| Command Prompt (CMD) | Manage user accounts and test security policies. |
| Event Viewer (`eventvwr.msc`) | Monitor and investigate security events. |

**Commands Used:**

| Command | Purpose |
|---|---|
| `net accounts` | Display password and account lockout policies. |
| `net user` | Manage and verify local user accounts. |
| `net user Security_Test * /add` | Create a temporary local user account. |
| `auditpol /get /category:*` | Display effective audit policy settings. |
| `runas` | Run an application under a different user account. |
| `whoami` | Verify the identity of the current user. |

## 🔐 Security Relevance

- Password policies improve account security by enforcing password length, complexity and history requirements.
- Account lockout policies protect user accounts against repeated password guessing.
- User Rights Assignment controls which actions users and groups are authorised to perform.
- Audit policies allow administrators to monitor security-related activities.
- Security event logs help administrators investigate authentication failures, account lockouts and suspicious behaviour.
- Testing security policies ensures that the configured restrictions work as intended.

## 📌 Lessons Learned

- How to access and configure Local Security Policy.
- How to configure password and account lockout policies.
- How user rights control local and remote access.
- The difference between basic and advanced audit policies.
- How to create local user accounts using Command Prompt.
- How to test password requirements and account lockout restrictions.
- How to verify automatic account unlocking.
- How to monitor and investigate security events using Event Viewer.
- The importance of testing and verifying security configurations.