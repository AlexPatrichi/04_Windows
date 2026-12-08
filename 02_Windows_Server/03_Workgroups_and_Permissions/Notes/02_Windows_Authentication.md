# Windows Authentication

**Network Applications | Solent University**

## 🎯 Objective

- Understand the difference between authentication and authorisation.
- Understand how Windows stores and verifies local user credentials.
- Understand how local and network authentication work.
- Understand the role of security identifiers (SIDs) and access tokens.
- Identify the security mechanisms involved in Windows authentication.

## 🧠 Authentication and Authorisation

Windows uses two fundamental security processes to control access to computers and resources:

**Authentication (Who are you?)** 
- Verifies the identity of a user.

**Authorisation (What are you allowed to do?)** 
- Determines what an authenticated user is allowed to access and what actions they can perform.

📋 **Practical Example:**

![Usern authentication and authorisation process.](../Images/02-authentication-process.png)

Step 1: John successfully logs into Windows using his username and password.
Step 2: Windows has verified his identity, but that does not mean John can access every departmental folder.

> ⚡ Successful authentication does not automatically grant access to all resources.

## 🧠 Security Account Manager (SAM)

The **Security Account Manager (SAM)** manages local user accounts and stores their information in a protected Windows database.

> ⚡ Each computer within a Windows Workgroup maintains its own SAM database.

### SAM Database Location

The SAM database is stored in the following Windows system location: `C:\Windows\System32\config\SAM`

> ⚡ The database is protected by Windows to prevent unauthorised access and modification.

### Information Stored in SAM

| Information | Description |
|---|---|
| Username | Identifies the local user account. |
| Password hash | A cryptographic representation of the user's password. |
| Security Identifier (SID) | A unique identifier associated with the user account. |
| Account status | Indicates whether the account is enabled or disabled. |
| Local group membership | Identifies the local groups to which users belong. |

### Independent User Accounts

Consider two computers within a Workgroup, PC01 and PC02, both containing a local user account called John.

- `PC01\John` — local account on PC01.
- `PC02\John` — local account on PC02.

Although both accounts have the same username, they are separate user accounts managed independently by each computer.

Changing the password on one computer does not change the password on the other.

> ⚡ SAM databases are managed independently and are not shared or synchronised between computers in a Workgroup.

**If both accounts are called John, how does Windows know that they are different accounts?** 

## 🧠 Password Hashing

Windows does not store passwords in their original form (plaintext) within the SAM database. Instead, it stores password hashes.

A **password hash** is a value generated from a password using a hashing algorithm.

Hashing is designed to be a one-way process, meaning that the original password cannot simply be recovered by reversing the hash.

![Local password verification using illustrative, shortened hashes.](../Images/02-password-hasing-verification.png)

> ⚡ Windows simply generates a new hash from the entered password and compares the new value with the one from SAM database.

### Hashing vs Encryption

| Hashing | Encryption |
|---|---|
| One-way process. | Two-way process. |
| Designed not to be reversible. | Can be reversed using the appropriate key. |
| Used for password verification. | Used to protect confidential data. |

> ⚡ Although hashing is a one-way process, weak passwords can still be discovered through password guessing. This is particularly important because the NT hash uses an older hashing algorithm that is not designed to resist modern password-cracking techniques.

## 🧠 Security Identifiers (SIDs)

A **Security Identifier (SID)** is a unique identifier that Windows assigns to user accounts and groups.

Although users are identified by their usernames, Windows internally uses SIDs to identify accounts and manage access permissions.

📋 **Practical Example:**

Consider the same computers within a Workgroup, PC01 and PC02, both containing a local user account called John.

![Illustrative SIDs for two independent local user accounts.](../Images/02-sids-local-user-accounts.png)

Although both accounts have the same username John, they have different SIDs and are recognised by Windows as separate security identities.

### SID and Access Permissions

Windows associates access permissions with SIDs rather than usernames.

- Renaming a user account does not change its SID.
- Changing a user's password does not change its SID.
- Deleting and recreating a user account generates a new SID.
- Permissions assigned directly to the original account do not automatically transfer to the new account.

> ⚡ The username identifies the account to the user, while the SID identifies the account to Windows.

### Viewing a User's SID

To display the SID of the currently logged-in user, open Command Prompt or PowerShell and execute: `whoami /user`

![The output displays the current username and its associated SID.](../Images/02-display-sid-command.png)

## 🧠 Local Authentication

Local authentication occurs when a user logs into a Windows computer using a local user account.

The computer verifies the user's credentials using its own SAM database without requiring a central authentication server.

📋 **Practical Example:**

Consider John logging into PC01 using his local username and password.

### Authentication Process

**1. Login Request:**
- John enters his username and password.

**2. Credential Processing:**
- Windows processes the entered password to generate its hash.

**3. Verification:**
- Windows verifies the credentials using the account information stored in its SAM database.
- Windows also checks whether the account is permitted to log on.

**4. Access Token:**
- If the credentials are valid and the account is permitted to log on, Windows creates an access token containing John's security information.

**5. Login Decision:**
- John is granted access to Windows if the required checks are successful. Otherwise, access is denied.

> ⚡ Local authentication is performed using the computer's own local account database.

## 🧠 Network Authentication (NTLM)

Network authentication occurs when a user attempts to access a resource hosted on another computer across the network.

In a Windows Workgroup, authentication commonly uses **NTLM (NT LAN Manager)**, provided it is permitted by the security settings.

NTLM is a Windows authentication protocol that uses a **challenge-response mechanism** to verify a user's identity.

### Challenge-Response Mechanism

- The computer hosting the resource generates a challenge.
- The requesting computer uses the user's credential information to generate a response.
- The computer hosting the resource verifies the response using its own account information.

This process allows the user's identity to be verified without transmitting the actual password across the network.

> ⚡ Unlike local authentication, network authentication involves communication between computers.

### Local vs Network Authentication

| Feature | Local Authentication | Network Authentication |
|---|---|---|
| Purpose | Log into a computer. | Access resources on another computer. |
| Computers involved | One computer. | Two or more computers. |
| Credential verification | Performed locally. | Performed by the resource-hosting computer in a Workgroup. |
| SAM database used | Local computer's SAM. | Resource-hosting computer's SAM when using local accounts. |
| Example | John logs into PC01. | John accesses the Sales folder on PC02. |

## 🧠 Authentication Sequence in a Workgroup

Consider a workgroup with two Windows computers. 
John is logged into **PC01** and wants to access a shared folder called `Sales` located on **PC02**.

![Authentication and authorisation between two computers in a Windows Workgroup.](../Images/02-authentication-sequence.png)

### Authentication — Are you really who you claim to be?
**1. Access Request:**
- John is using PC01 and wants to access the shared Sales folder on PC02 (`\\PC02\Sales`).
- Before PC02 allows John to access the folder, it needs to verify his identity.

**2. NTLM Challenge:**
- PC02 needs to verify John's identity. It sends a random challenge to PC01 to prove that John knows the correct password.

**3. NTLM Response:**
- PC01 uses John's password information to generate a response and sends it back to PC02. This allows John to prove his identity without sending his actual password over the network.

**4. Verification:**
- PC02 checks the response using the password hash stored in its own SAM database. If the response is correct, John's identity is confirmed.

**5. Access Token:**
- Windows creates an access token on PC02, which acts like a digital identity card containing John's unique security identifier (SID) and the groups he belongs to.

### Authorisation — Are you allowed to access this resource?
**6. Permission Check:**
- PC02 checks John's access token to determine whether he has permission to access the Sales folder.

**7. Access Decision:**
- If John has the required permissions, he can access the folder. Otherwise, access is denied.

## 📌 Key Concepts to Remember

- Authentication verifies a user's identity, while authorisation determines what the user is allowed to access.
- Each computer in a Workgroup maintains its own SAM database.
- Windows stores password hashes rather than plaintext passwords in SAM.
- Local user accounts are managed independently on each computer.
- Windows uses SIDs to identify user accounts and groups.
- Local authentication verifies credentials using the computer's own SAM database.
- NTLM uses a challenge-response mechanism for network authentication.
- Access tokens contain security information used by Windows to make access control decisions.
- Successful authentication does not automatically grant access to all resources.

## 🔐 Security Relevance

Authentication is a fundamental part of Windows security because it helps prevent unauthorised users from accessing computers and network resources.

To maintain a secure authentication environment, administrators should:

- Use strong and unique passwords.
- Protect local user account information and the SAM database.
- Configure appropriate password and account lockout policies.
- Assign users only the permissions and privileges they need.
- Monitor successful and failed authentication attempts.
- Restrict legacy authentication protocols such as NTLM where possible.

> ⚡ Authentication establishes identity, while authorisation ensures that authenticated users can only access the resources they are permitted to use.