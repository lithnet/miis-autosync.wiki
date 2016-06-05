The AutoSync service supports using mail servers that require credentials or more advanced settings like configuring TLS. This requires some manual configuration.
## Step 1: Modify the Lithnet.Miiserver.AutoSync.exe.config file
In the ```Lithnet.Miiserver.AutoSync.exe.config``` file, located in the application installation folder, add the following section to the file, modifying the values as appropriate for your environment
```xml
 <system.net>
    <mailSettings>
      <smtp from="test@foo.com">
        <network host="smtpserver1" port="25" userName="username" password="secret" defaultCredentials="true" />
      </smtp>
    </mailSettings>
  </system.net>
```

## Step 2: Modify the registry
In the following registry key
```
HKLM\Software\Lithnet\MiisAutoSync
```
Create a new string value named ```UseAppConfigMailSettings``` with a value of ```1```

## Step 3: Restart the AutoSync service
Restart the autosync service for the new settings to take effect