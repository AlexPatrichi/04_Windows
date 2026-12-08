# Local Security Policies

**Network Applications | Solent University**

## 🎯 Objective

- Understand the purpose of local security policies.
- Understand password and account lockout policies.
- Understand user rights and security options.
- Understand the purpose of auditing.
- Identify how local security policies are managed in Windows.

## 🧠 Local Security Policies

A **local security policy** is a set of rules that controls the security settings of an individual Windows computer.

These rules allow administrators to control how users authenticate, what system-level actions they can perform and which security events are recorded.

### Common Security Policy Categories

| Policy | Purpose |
|---|---|
| Password Policy | Controls password requirements. |
| Account Lockout Policy | Controls account lockout after failed login attempts. |
| User Rights Assignment | Controls which system-level actions users can perform. |
| Audit Policy | Determines which security events are recorded. |
| Security Options | Controls additional system security settings. |

> ⚡ In a Windows Workgroup, local security policies are configured and managed independently on each computer.

## 🧠 Password Policy

A **password policy** defines the rules that users must follow when creating or changing their passwords.

### Common Password Policy Settings

| Setting | Description |
|---|---|
| Minimum password length | Defines the minimum number of characters required. |
| Password complexity | Defines complexity requirements for passwords. |
| Enforce password history | Prevents users from reusing a specified number of previous passwords. |
| Maximum password age | Determines how long a password can be used before it must be changed. |
| Minimum password age | Determines how soon a user can change their password again. |

📋 **Practical Example:**

An administrator configures a minimum password length of 12 characters.
If a user attempts to create a password containing fewer than 12 characters, Windows rejects it.

> ⚡ Password policies help prevent users from choosing weak passwords.

## 🧠 Account Lockout Policy

An **account lockout policy** temporarily locks a user account after a specified number of failed login attempts.

This helps protect accounts against repeated password guessing.

### Account Lockout Settings

| Setting | Description |
|---|---|
| Account lockout threshold | Number of failed login attempts before the account is locked. |
| Account lockout duration | How long the account remains locked. |
| Reset account lockout counter after | How long Windows waits without another failed attempt before resetting the failed login counter. |

📋 **Practical Example:**

An administrator configures the following settings:

| Setting | Configured Value |
|---|---|
| Account lockout threshold | 3 failed attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

If a user enters an incorrect password 3 times without the counter being reset, Windows locks the account for 15 minutes.

> ⚡ Account lockout policies help protect against repeated password guessing attempts.

## 🧠 User Rights Assignment

**User Rights Assignment** determines which system-level actions users and groups are allowed to perform.

### Common User Rights

| User Right | Description |
|---|---|
| Allow log on locally | Allows users to log into the computer directly. |
| Allow log on through Remote Desktop Services | Allows users to log in remotely using Remote Desktop. |
| Shut down the system | Allows users to shut down the computer. |
| Back up files and directories | Allows users to perform backup operations. |
| Deny log on locally | Prevents users from logging into the computer directly. |

### User Rights vs Resource Permissions

| User Rights | Resource Permissions |
|---|---|
| Control system-level actions. | Control access to specific resources. |
| Example: Log into Windows Server remotely. | Example: Read or modify files in the Sales folder. |

> ⚡ User rights determine what users can do on the system, while resource permissions determine how they can access specific resources.

## 🧠 Audit Policy

An **audit policy** determines which security-related activities Windows records.

These records help administrators monitor system activity and investigate security incidents.

### Common Audit Events

| Event | Description |
|---|---|
| Logon events | Records login activity. |
| Account management | Records changes to user accounts and groups. |
| Object access | Records access to configured resources, such as files and folders. |
| Policy change | Records changes to security policies. |

Windows can be configured to record:

- **Success:** An operation completed successfully.
- **Failure:** An operation failed.

📋 **Practical Example:**

If auditing for failed login attempts is enabled, Windows records unsuccessful authentication attempts.
Administrators can view these records using **Event Viewer**.

`Event Viewer → Windows Logs → Security`

> ⚡ Auditing helps administrators identify suspicious activity and investigate security incidents.

## 🧠 Security Options

**Security Options** allow administrators to configure additional Windows security settings.

### Common Security Options

| Setting | Purpose |
|---|---|
| Accounts: Guest account status | Enables or disables the built-in Guest account. |
| Accounts: Rename administrator account | Changes the name of the built-in Administrator account. |
| Interactive logon: Machine inactivity limit | Automatically locks the computer after a period of inactivity. |
| Interactive logon: Message text for users attempting to log on | Displays a message before users log into Windows. |
| Network security: LAN Manager authentication level | Controls which NTLM authentication versions are used or accepted. |

These settings allow administrators to improve security according to organisational requirements.

## 🧠 Managing Local Security Policies

Windows provides a graphical tool called **Local Security Policy** for managing local security settings.

The console can be opened by executing: `secpol.msc`

### Local Security Policy Console

| Category | Description |
|---|---|
| Account Policies | Contains password and account lockout policies. |
| Local Policies | Contains audit policy, user rights assignment and security options. |
| Advanced Audit Policy Configuration | Provides more detailed control over security auditing. |

Administrators can select a policy, view its current settings and modify it according to organisational requirements.

## 📌 Key Concepts to Remember

- Local security policies define security rules for individual Windows computers.
- Password policies control password requirements.
- Account lockout policies protect against repeated password guessing.
- User rights control system-level actions.
- Audit policies determine which security events are recorded.
- Local security policies can be managed using `secpol.msc`.

## 🔐 Security Relevance

Proper configuration of local security policies helps protect Windows computers against unauthorised access and security threats.

Administrators should:

- Enforce strong password requirements.
- Configure appropriate account lockout settings.
- Assign user rights according to the principle of least privilege.
- Monitor security events.
- Regularly review security policy settings.

> ⚡ Local security policies provide a foundation for securing individual computers within a Windows Workgroup.