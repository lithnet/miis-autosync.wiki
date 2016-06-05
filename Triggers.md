Triggers are PowerShell scripts that allow you to specify an action that AutoSync should queue for execution. Each management agent can have an unlimited number of triggers. 

### Trigger template
At its simplest form, a trigger is just a PowerShell script file that contains a single function ```Get-RunProfileToExecute```. The script writes out the name of the run profile to execute, and AutoSync queues the job to run on the management agent
```powershell
# Run a delta import every 5 minutes
function Get-RunProfileToExecute 
{
	Sleep (60 * 5);
	write-output "DI";
}
```
This example is used to execute the run profile ```DI``` every 5 minutes. 
AutoSync will call ```Get-RunProfileToExecute``` every 5 seconds, so it is important for performance reasons to ensure you add a Sleep command into your script if it is not essential check that frequently. 

AutoSync will read and execute run profiles received from the pipeline using the ```Write-Output```. A single call can return multiple run profiles, which will be executed in order. It is also acceptable to not return any run profile name at all.

### Trigger file names
Trigger files must be named as follows and placed in the configuration directory specified during [[installation|Installing-AutoSync]].
```
Trigger-{ManagementAgentName}-{TriggerName}.ps1
```
Where ```{ManagementAgentName}``` is the name of the Management Agent as it appears in the sync service, and ```{TriggerName}``` is user-defined name for the trigger. Some examples of trigger file names include
```
Trigger-ADMA-NightlyFI.ps1
Trigger-FIMMA-WeeklyFS.ps1
Trigger-ACMA-PendingChangesCheck.ps1
```

### Scheduling run profiles
A common requirement is to schedule run profiles to be executed at certain times of the day or week. 
#### Scheduling a nightly full import
The example below demonstrates scheduling a full import to execute at 2am. The script will work out how long until 2am, and sleep until that time. 
```powershell
# Run a full import nightly at 2am
function Get-RunProfileToExecute 
{
    $hourOfDay = 2; # 2am

    # Do not modify below this line
    [DateTime]$current = [DateTime]::Now;
    [DateTime]$target = $current.Date.AddHours($hourOfDay);
    if ($target -lt $current)
    {
        $target = $target.AddDays(1); 
    }
   
    [TimeSpan]$waitInterval = $target - $current;

    Sleep $waitInterval.TotalSeconds;

    Write-Output "FI";
}

```

#### Scheduling a weekly full sync
```powershell
# Run a full sync every Saturday night at 3am
function Get-RunProfileToExecute 
{
    $targetDayOfWeek = [int32][DayOfWeek]::Saturday;
    $hourOfDay = 3;

    # Do not modify below this line
    [DateTime]$current = [DateTime]::Now;
    [DateTime]$target = $current.Date.AddHours($hourOfDay); 
    
    [int32]$startDay = [int32]$target.DayOfWeek;

    if ($targetDayOfWeek -lt $startDay)
    {
        $targetDayOfWeek += 7;
    }

    $target = $target.AddDays($targetDayOfWeek - $startDay);
   
    if ($target -lt $current)
    {
        $target = $target.AddDays(7);
    }

    [TimeSpan]$waitInterval = $target - $current;

    Sleep $waitInterval.TotalSeconds;

    Write-Output "FS"
}

```
### Advanced triggers
Simple triggers need only return the name of the run profile to execute, but more advanced triggers can specify additional execution options by returning an ```Lithnet.Miiserver.Autosync.ExecutionParameters``` object. 
This object provides the ability to execute a run profile by 'type' rather than by name, as well as specifying that a run profile should be run exclusively.
#### Running a profile exclusively
The following example demonstrates the weekly full sync as shown above, but specifies an ```ExecutionParameters``` object that contains the ```Exclusive = $true``` parameter. When an exclusive run profile is queued
- AutoSync prevents any new jobs from starting
- AutoSync waits for all existing jobs to finish
- AutoSync executes the exclusive job
- When the exclusive job finishes, AutoSync resumes normal operations

```powershell
# Run a full sync every Saturday night at 3am
function Get-RunProfileToExecute 
{
    $targetDayOfWeek = [int32][DayOfWeek]::Saturday;
    $hourOfDay = 3;

    # Do not modify below this line
    [DateTime]$current = [DateTime]::Now;
    [DateTime]$target = $current.Date.AddHours($hourOfDay); 
    
    [int32]$startDay = [int32]$target.DayOfWeek;

    if ($targetDayOfWeek -lt $startDay)
    {
        $targetDayOfWeek += 7;
    }

    $target = $target.AddDays($targetDayOfWeek - $startDay);
   
    if ($target -lt $current)
    {
        $target = $target.AddDays(7);
    }

    [TimeSpan]$waitInterval = $target - $current;

    Sleep $waitInterval.TotalSeconds;

    $p = New-Object Lithnet.Miiserver.Autosync.ExecutionParameters;
    $p.RunProfileName = "FS";
    $p.Exclusive = $true;
    write-output $p
}
```
#### Executing a run profile by type
If you are writing trigger scripts for extensibility across environments, or for distribution with software you have written, you may not know the name of the run profile in the target environment you want to execute, but you know what type needs to be executed. In the example below, we specify only that we want to perform a 'DeltaImport' every 5 minutes. AutoSync will find the appropriate run profile and execute it.
```powershell
function Get-RunProfileToExecute 
{ 
    Sleep (5 * 60);

    $p = New-Object Lithnet.Miiserver.Autosync.ExecutionParameters;
    $p.RunProfileType = "DeltaImport";
    write-output $p
}

```
Allowed values for RunProfileType:

- DeltaImport 
- FullImport 
- Export 
- DeltaSync 
- FullSync 

### Storing variables between runs
The PowerShell session state is saved between runs, so you can set variables outside of the ```Get-RunProfileToExecute``` function and they will persist between calls.