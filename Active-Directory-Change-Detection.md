### Automatic configuration
AutoSync has support for automatically detecting changes in Active Directory, and triggering an import. In order to do this, is sets up an LDAP persistent search, to detect directory changes in the object classes specified in the AD MA. 

AutoSync will automatically detect an AD MA, and bind to the directory using the identity of the service account that is running AutoSync. If the target active directory is in another domain, you may need specify alternate credentials.

### Manual configuration

When manual control is required, the [[Get-MAConfiguration|Management Agent Configuration]] function is used to create a new listener configuration. In the example below, the ```ADListenerConfiguration``` object is used to define the parameters of the AD listener. If the credentials are omitted, then the service account credentials are used.

```powershell
function Get-MAConfiguration
{

    Write-Output @{
    # The run profile to execute after an export to confirm the exported changed
    ConfirmingImportRunProfileName = "DI";
            
    # The run profile to execute when polling for changes
    ScheduledImportRunProfileName = "DI";

    # The run profile to use to export pending changes 
    ExportRunProfileName = "EALL";

    # The management agent's delta import profile. Specify the name of the full import profile if delta imports are not supported
    DeltaImportRunProfileName = "DI";

    # The management agent's delta sync profile
    DeltaSyncRunProfileName =  "DS";
                
    # The management agent's full import profile 
    FullImportRunProfileName = "FI";

    # The management agent's full sync profile
    FullSyncRunProfileName = "FS";

    # Indicates that the management agent should be executed 
    Disabled = $false;

    # Specifies the type of import scheduling to use. 
    #	 Disabled = Stops the configuration of an automatic import schedule
    #	 Enabled =  Enables the automatic import schedule. The schedule will be triggered according to the AutoImportIntervalMinutes value 
    #    Default =  Enables the automatic import schedule only if the MA has more import attribute flows than export attribute flows. If the MA has more EAFs, it is
    #			    considered a 'target' system, and only confirming imports will be performed.
    AutoImportScheduling = "Default";

    # The amount of time that can pass before an import is performed. Note that a scheduled import is only performed if another operation has not triggered
    # an import within the specified interval period. If this value is 0, then the scheduler will examine the run history to determine how often imports have
    # been run in the past, and derrive an appropriate value accordingly.
    AutoImportIntervalMinutes = 15;

    # Setting this to true will prevent automatic configuration of change detection in Active Directory and FIM Service
    DisableDefaultTriggers = $true;
    }
    
    # Create a new ADListenerConfig item to override the automatic discovery;
    
    $ADListenerConfig = New-Object Lithnet.Miiserver.AutoSync.ADListenerConfiguration;
    $ADListenerConfig.BaseDN = "OU=IdM Managed Objects,dc=zaf,dc=lithnet,dc=local";
    $ADListenerConfig.HostName = "zaf.lithnet.local";
    $ADListenerConfig.LastLogonTimestampOffsetSeconds = 120;
    $ADListenerConfig.MinimumTriggerIntervalSeconds = 600;
    $ADlistenerConfig.ObjectClasses = @("user","group");
    $ADListenerConfig.Credentials = New-Object System.Net.NetworkCredential "svc-FIMADAccess", "<password>";

    # Send the object to the pipeline
    Write-Output $ADListenerConfig;
}
```
### ADListenerConfiguration settings

| Setting | Value | Default |
| --- | ----- | --- |
| BaseDN | The base DN that you are interested in getting change notifications for | The base DN specified in the MA configuration |
| HostName | The Active Directory server to bind to | The hostname as specified in the MA configuration |
| LastLogonTimestampOffsetSeconds | A change event is raised by the directory when ANY attribute changes - even if it is something like the last logon timestamp attributes. Updates to these attributes can be very frequent, and may trigger a constant sequential cycle of imports, defeating the purpose of change detection (you might as well have the MA on a continuous import loop). The setting tells AutoSync that if a change comes in, with last logon timestamp value in the last 120 seconds (as per the example above), then ignore the change completely. | 2 minutes |
| MinimumTriggerIntervalSeconds | Prevents continuous import loops as described above by only passing through changes in the directory once per specified interval | 10 minutes | 
| Object classes | The object classes to processes changes for | The object classes specified in the MA configuration |
| Credentials | Optional. The credentials to use to bind to the target directory | The identity of the AutoSync service is used if no credentials are specified |

### Permissions
The AD Change Listener does not require any permissions over and above a standard user account. Read permissions to the base DN are all that are required.