Upon startup, AutoSync will perform a discovery operation to configure itself against the synchronization service. This configuration discovery is designed to accommodate common sync engine configurations, but may require tweaking to support your specified environment. This topic explains what automatic configuration entails, and how to override it to suit your environment.

## Automatic configuration
The AutoSync service performs the following steps at start up
1. Looks for an Active Directory management agent, and sets up a listener to detect changes
2. Looks for a FIM MA, and sets up a listener to detect changes
3. Finds each MAs run profiles, and enables automatic operation for management agents with either an import profile, an export profile, or both

[FIM service change listener configuration]
[AD change listener configuration]

## Manual configuration
Rather than relying on automatic configuration, each MA can be manually configured with a PowerShell file.

### Configuration file format
The ```Get-MAConfiguration``` function returns a hashtable of values that describe the configuration of the MA. 
```powershell
function Get-MAConfiguration
{
	# Use this function to define the configuration parameters for the management agent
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

		# Indicates that the management agent is disabled and not managed by AutoSync
		Disabled = $false;

		# Specifies the type of import scheduling to use. 
		#	 Disabled = Stops the configuration of an automatic import schedule
		#	 Enabled =  Enables the automatic import schedule. The schedule will be triggered according to the AutoImportIntervalMinutes value 
		#    Default =  Enables the automatic import schedule only if the MA has more import attribute flows than export attribute flows. If the MA has more EAFs, it is
		#			    considered a 'target' system, and only confirming imports will be performed.
		AutoImportScheduling = "Default";

		# The amount of time that can pass before an import is performed. Note that a scheduled import is only performed if another operation has not triggered
		# an import within the specified interval period. If this value is 0, then the scheduler will examine the run history to determine how often imports have
		# been run in the past, and derive an appropriate value accordingly.
		AutoImportIntervalMinutes = 15;

		# Setting this to true will prevent automatic change detection in Active Directory and FIM Service
		DisableDefaultTriggers = $false;
	}
}

```


### Configuration file naming
Configuration files must be named as follows and placed in the configuration directory specified during [[installation|Installing-AutoSync]].
```
Config-{ManagementAgentName}.ps1
```
Where ```{ManagementAgentName}``` is the name of the Management Agent as it appears in the sync service. Some examples of config file names include
```
Config-ADMA.ps1
Config-HR System.ps1
Config-FIM MA.ps1
```
