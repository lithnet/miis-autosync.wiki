# Installation Prerequisites
AutoSync requires the following software components to work correctly
- Microsoft .NET Framework 4.5 or later
- Microsoft Forefront Identity Manager 2010 R2 version 4.1.3441 or later
- PowerShell 3.0 or later

The AutoSync service can only be installed on the same server as the FIM Synchronization Service

# Run profile configuration
A key feature of AutoSync is that it will run only the operations that are needed, when they are needed. In order to do so, AutoSync needs to be able to have full control over the specific run profiles that are being executed. 

*AutoSync does not support multi-step run profiles* 

If you do not have single-step run profiles created for your MAs, you will need to create them. Run profile names are not important (AutoSync will find them no matter what they are called), but the following can be used if you are stuck for ideas.

| Name | Type |
| --- | --- |
| DI | Delta import |
| FI | Full import |
| DS | Delta synchronization |
| FS | Full synchronization |
| EALL | Export (all items) |
It is important to note that for run profile discovery, AutoSync will ignore any run profile that is a 'drop file only' profile, or has threshold limits.

AutoSync will detect management agents without import or export profiles, and appropriately treat them as read-only or write-only management agents.

# Service account and permissions
AutoSync requires a standard user service account that has the following permissions

- Membership in the **FIMSyncAdmins** group
- Optionally, if a FIM MA is in use, the service account must have permissions to read from the request history. Read permissions on the following attributes of all 'Request' objects is required.
 - **msidmCompletedTime**
 - **ObjectID**
 - **DisplayName**

If an AD MA is detected, AutoSync will automatically set up a change listener for that domain. The change listener does not require any special user permissions, but it will use the service account to connect by default. To specify another account, see the topic on [[Active Directory Change Detection]].