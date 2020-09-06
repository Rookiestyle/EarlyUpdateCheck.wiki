One-click plugin updates is a feature of EarlyUpdateCheck that simplifies updating **my** plugins.

[Usage instructions](#usage-instructions)  
[Windows UAC / User Account Control](#windows-uac--user-account-control)

## Usage instructions
If this feature is active and updates for any of my plugins are available, the *Update check* form will let you update to a newer version of any of my plugins. This is not fully automated, you can still decide whether you want to update or not.
  
All plugins with pending updates are preselected by default.  
Possible values in the *Update* column:
* Green icon = A newer version of this plugin is available, clicking *Start update* will update the plugin
* Gray icon =  A newer version of this plugin is available, clicking *Start update* will **not** update the plugin
* No icon = No newer version of this plugin is available or it's none of my plugins

Select all plugins you wish to update and click *Start Update*.\
Once the plugins have been updated, you need to restart KeePass.\
![Update](https://raw.githubusercontent.com/Rookiestyle/EarlyUpdateCheck/master/images/EarlyUpdateCheck%20One%20Click%20Update%201.png)

## Windows UAC / User Account Control
EarlyUpdateCheck needs to have write access to the KeePass plugin folder, otherwise the updated plugins cannot be saved.  
Most of the times, this happens if KeePass is installed in the *Programs* folder as this is a protected folder by default and requires elevated access rights.

If no write access is given, EarlyUpdateCheck can try an alternative approach which utilizes [UAC](https://docs.microsoft.com/windows/security/identity-protection/user-account-control/how-user-account-control-works).  
A message is shown during the update process to inform you about this. If you confirm, the standard windows consent or credential prompt (cf. [UAC](https://docs.microsoft.com/windows/security/identity-protection/user-account-control/how-user-account-control-works) link) can be shown.

![UAC info!](https://raw.githubusercontent.com/Rookiestyle/EarlyUpdateCheck/master/images/EarlyUpdateCheck%20One%20Click%20Update%20UAC.png)