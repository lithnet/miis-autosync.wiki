### Summary
The AutoSync service will automatically detect the FIM Service MA, and setup a listener for changes.

### Permissions
The AutoSync service account requires permission to read the following attributes on all ```Request``` objects
- msidmCompletedTime
- DisplayName
- ObjectID
- ObjectType

### Configuration
The AutoSync service will obtain the configuration information needed from the FIM MA itself. No manual configuration is required. 

However, you can disable the listener completely by setting the ```DisableDefaultTriggers``` setting to ```$true``` in the [[Get-MAConfiguration|Management Agent Configuration]] function.