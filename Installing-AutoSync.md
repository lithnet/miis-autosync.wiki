# Installing AutoSync
### Step 1: Download 
Download the installer from the [releases page](https://github.com/lithnet/miis-autosync/releases/)

### Step 2: Configure and Install Prerequisites 
Read the installation [[prerequisites]] and create the service account

### Step 3: Install the service

##### Specify the service account credentials
Provide the details of the account created in the [[prerequisites]] section. Note the password is not validated by the installer, so ensure it is correct.

![](images/install-service-account.png)

##### Specify the configuration paths
Specify the paths that AutoSync will use to write its log files and save run history if configured to do so. The configuration path will be used by the service to find triggers and management agent configuration files that you provide 

![](images/install-config-paths.png)

##### Specify the mail server settings
AutoSync can send email alerts when a run profile fails to complete successfully. Provide the settings for your mail server here. If you require more advanced mail settings such as specifying credentials, see the topic on [[advanced mail configuration]]

![](images/install-mail-settings.png)

### Step 4: Setup triggers and configuration
See the topic on [[triggers]] and [[management agent configuration]] for more details on how to override the default settings discovery, and customize the behaviour of AutoSync.