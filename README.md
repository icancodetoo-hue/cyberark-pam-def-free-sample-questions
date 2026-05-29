# CyberArk Defender – PAM (PAM-DEF) Free Sample Questions

Prepare for the **CyberArk Defender – PAM** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/cyberark/pam-def/).*

## Sample Questions

### Question 1

In the Private Ark client, how do you add an LDAP group to a CyberArk group?

- A) Select Update on the CyberArk group, and then click Add > LDAP Group
- B) Select Update on the LDAP Group, and then click Add > LDAP Group.
С. Select Member Of on the CyberArk group, and then click Add > LDAP Group
- C) Select Member Of on the LDAP group, and then click Add > LDAP Group

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Select Update on the CyberArk group, and then click Add > LDAP Group**
</details>

---

### Question 2

Your organization has a requirement to allow only one user to "check out passwords" and connect through the PSM securely.
What needs to be configured in the Master policy to ensure this will happen?

- A) Enforce check-in/check-out exclusive access = active; Require privileged session monitoring and isolation = active
- B) Enforce check-in/check-out exclusive access = inactive; Require privileged session monitoring and isolation = inactive
- C) Enforce check-in/check-out exclusive access = inactive; Record and save session activity = active
- D) Enforce check-in/check-out exclusive access = active; Record and save session activity = inactive

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Enforce check-in/check-out exclusive access = active; Require privileged session monitoring and isolation = active**
</details>

---

### Question 3

Where can you assign a Reconcile account? (Choose two.)

- A) in PVWA at the account level
- B) in PVWA in the platform configuration
- C) in the Master policy of the PVWA
- D) at the Safe level
- E) in the CPM settings

<details>
<summary>Click to reveal answer</summary>

**Answer: A) in PVWA at the account level and B) in PVWA in the platform configuration**
</details>

---

### Question 4

Users are unable to launch Web Type Connection components from the PSM server. Your manager asked you to open the case with CyberArk Support.
Which logs will be most useful for the CyberArk Support Team to debug the issue? (Choose three.)

- A) PSMConsole.log
- B) PSMDebug.log
- C) PSMTrace.log
- D) <Session_ID>.Component.log
- E) PMconsole.log
- F) ITALog.log

<details>
<summary>Click to reveal answer</summary>

**Answer: A) PSMConsole.log and C) PSMTrace.log and D) <Session_ID>.Component.log**
</details>

---

### Question 5

How do you create a cold storage backup?

- A) On the DR Vault, install PAReplicate according to the Installation guide, configure the logon ini file, and define the Schedule tasks for full and incremental backups
- B) Install the Vault Backup utility on a different machine from the Enterprise Password Vault server and trigger the full backup
- C) Configure the backup options in the PVWA
- D) On the DR Vault, configure the cold storage backup path in TSParm.ini file

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Install the Vault Backup utility on a different machine from the Enterprise Password Vault server and trigger the full backup**
</details>

---

### Question 6

Which statement is true about setting the reconcile account at the platform level?

- A) This is the only way to enable automatic reconciliation of account passwords
- B) CPM performance will be improved when the reconcile account is set at the platform level
- C) rule can be used to specify the reconcile account dynamically or a specific reconcile account can be selected
- D) This configuration prevents the association from becoming broken if the reconcile account is moved to a different safe

<details>
<summary>Click to reveal answer</summary>

**Answer: C) rule can be used to specify the reconcile account dynamically or a specific reconcile account can be selected**
</details>

---

### Question 7

In a default CyberArk installation, which group must a user be a member of to view the "reports" page in PVWA?

- A) PVWAMonitor
- B) ReportUsers
- C) PVWAReports
- D) Operators

<details>
<summary>Click to reveal answer</summary>

**Answer: A) PVWAMonitor**
</details>

---

### Question 8

Which statement is correct concerning accounts that are discovered, but cannot be added to the Vault by an automated onboarding rule?

- A) They are added to the Pending Accounts list
- B) They cannot be onboarded to the Password Vault
- C) They must be uploaded using third party tools
- D) They are not part of the Discovery Process

<details>
<summary>Click to reveal answer</summary>

**Answer: A) They are added to the Pending Accounts list**
</details>

---

### Question 9

What are common ways that organizations leverage the CyberArk Blueprint for Identity Security Success? (Choose three.)

- A) to understand the identity attack chain
- B) to discover all digital identities
- C) to describe the explicit order of operations for Identity Security
- D) to assess an organization’s security posture
- E) to build an Identity Security roadmap
- F) to secure their human identities

<details>
<summary>Click to reveal answer</summary>

**Answer: A) to understand the identity attack chain and D) to assess an organization’s security posture and E) to build an Identity Security roadmap**
</details>

---

### Question 10

What can you do to ensure each component server is operational?

- A) Logon to PVWA with v10 UI, navigate to Healthcheck, and validate each component server is connected to the Vault
- B) Ping each component server to ensure connectivity
- C) Use the PrivateArk client to connect to the Vault server and validate all the services are running
- D) Install the Vault Server interface on a remote machine to avoid interactive logon to the Vault OS and review the ITALog.log through the Vault Server interface

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Logon to PVWA with v10 UI, navigate to Healthcheck, and validate each component server is connected to the Vault**
</details>

---

### Question 11

You are configuring a Vault HA cluster.

Which file should you check to confirm the correct drives have been assigned for the location of the Quorum and Safes data disks?

- A) ClusterVault.ini
- B) my.ini
- C) vault.ini
- D) DBParm.ini

<details>
<summary>Click to reveal answer</summary>

**Answer: A) ClusterVault.ini**
</details>

---

### Question 12

Which tools can you use to identify the machines and accounts that create the highest risk and are exposed to lateral movement? (Choose two.)

- A) Accounts Discovery Feed
- B) CyberArk DNA Report
- C) REST API Scripts
- D) CyberArk DNA Map
- E) Get-LocalUser Powershell cmdlet

<details>
<summary>Click to reveal answer</summary>

**Answer: B) CyberArk DNA Report and D) CyberArk DNA Map**
</details>

---

### Question 13

Which CyberArk utility allows you to create lists of Master Policy Settings, owners and safes for output to text files or MSSQL databases?

- A) Export Vault Data
- B) Export Vault Information
- C) PrivateArk Client
- D) Privileged Threat Analytics

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Export Vault Data**
</details>

---

### Question 14

Which processes reduce the risk of credential theft? (Choose two.)

- A) require dual control password access approval
- B) require password change every X days
- C) enforce check-in/check-out exclusive access
- D) enforce one-time password access

<details>
<summary>Click to reveal answer</summary>

**Answer: B) require password change every X days and D) enforce one-time password access**
</details>

---

### Question 15

A recently-hired colleague onboarded five new Local Accounts that are used for five standalone Windows Servers. After attempting to connect to the servers from PVWA, the colleague noticed that the "Connect" button was greyed out for all five new accounts.

What can you do to help your colleague resolve this issue? (Choose two.)

- A) Verify that the address field is populated with an IP or FQDN of each server
- B) Verify that the correct PSM connection component appears within account platform settings
- C) Verify that the address field is blank and that the correct PSM connection component appears within account platform settings
- D) Notify the Windows Team that created the new accounts that the CyberArk PAM solution is not designed to manage local accounts on Windows Servers
- E) Verify that the "Disable automatic management for this account" setting for each account is not enabled

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Verify that the address field is populated with an IP or FQDN of each server and B) Verify that the correct PSM connection component appears within account platform settings**
</details>

---

### Question 16

Which parameters can be used to harden the Credential Files (CredFiles) while using CreateCredFile Utility? (Choose three.)

- A) OS Username
- B) Current machine IP
- C) Current machine hostname
- D) Operating System Type (Linux/Windows/HP-UX)
- E) Vault IP Address
- F) Time Frame

<details>
<summary>Click to reveal answer</summary>

**Answer: A) OS Username and B) Current machine IP and C) Current machine hostname**
</details>

---

### Question 17

Which usage can be added as a service account platform?

- A) Kerberos Tokens
- B) IIS Application Pools
- C) PowerShell Libraries
- D) Loosely Connected Devices

<details>
<summary>Click to reveal answer</summary>

**Answer: B) IIS Application Pools**
</details>

---

### Question 18

You have been asked to turn off the time access restrictions for a safe.

Where is this setting found?

- A) PrivateArk Client
- B) RestAPI
- C) PVWA
- D) Vault

<details>
<summary>Click to reveal answer</summary>

**Answer: A) PrivateArk Client**
</details>

---

### Question 19

When should vault keys be rotated?

- A) when it is copied to file systems outside the vault
- B) annually
- C) whenever a CyberArk user leaves the organization
- D) when migrating to a new data center

<details>
<summary>Click to reveal answer</summary>

**Answer: A) when it is copied to file systems outside the vault**
</details>

---

### Question 20

You have been given the requirement that certain accounts cannot have their passwords updated during business hours.

How can you set up a configuration to meet this requirement?

- A) Change settings on the CPM configuration safe so that access is permitted after business hours only
- B) Update the password change parameters of the platform to match the permitted time frame
- C) Disable automatic CPM management for all accounts that are assigned to this platform
- D) Add an exception to the Master Policy to allow the action for this platform during the permitted time

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Update the password change parameters of the platform to match the permitted time frame**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch PAM-DEF Practice Simulator**](https://mockingowl.com/exams/cyberark/pam-def/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full PAM-DEF Exam**](https://mockingowl.com/exams/cyberark/pam-def/)

---

*PAM-DEF practice test, CyberArk PAM defender, PAM-DEF exam, CyberArk privileged access, CyberArk PAM certification*
