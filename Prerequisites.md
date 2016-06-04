# Installation Prerequisites
AutoSync requires the following software components to work correctly
- Microsoft .NET Framework 4.5 or later
- Microsoft Forefront Identity Manager 2010 R2 version 4.1.3441 or later
- PowerShell 3.0 or later

The AutoSync service can only be installed on the same server as the FIM Synchronization Service

# Service account and permissions
AutoSync requires a standard user service account that has the following permissions

- Membership in the **FIMSyncAdmins** group
- Optionally, if a FIM MA is in use, the service account must have permissions to read from the request history. Read permissions on the following attributes of all 'Request' objects is required.
 - **msidmCompletedTime**
 - **ObjectID**
 - **DisplayName**

If an AD MA is detected, AutoSync will automatically set up a change listener for that domain. The change listener does not require any special user permissions, but it will use the service account to connect by default. To specify another account, see the topic on [[Configuring the AD listener]].