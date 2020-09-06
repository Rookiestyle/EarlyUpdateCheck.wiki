*One-click plugin updates* is a feature of EarlyUpdateCheck that simplifies updating **my** plugins.

[Usage instructions](#usage-instructions)  
[Windows UAC / User Account Control](#windows-uac--user-account-control)

## Usage instructions
If this feature is active and updates for any of my plugins are available, the *Update check* form will let you select/deselect plugins that have an update pending.
All plugins with pending updates are preselected by default, click the green icon in the *Update* column to deselect it.  
A deselected plugin will show a grey icon.  
Plugins that have no pending updates won't show an icon. The same applies to plugins from other authors.


Select all plugins you wish to update and click *Start Update*.\
![Update](https://raw.githubusercontent.com/Rookiestyle/EarlyUpdateCheck/master/images/EarlyUpdateCheck%20One%20Click%20Update%201.png)

Once the plugins have been updated, you need to restart KeePass.\
![Restart](https://raw.githubusercontent.com/Rookiestyle/EarlyUpdateCheck/master/images/EarlyUpdateCheck%20One%20Click%20Update%202.png)

## Windows UAC / User Account Control
EarlyUpdateCheck needs to have write access to the KeePass plugin folder, otherwise the updated plugins cannot be saved.  
Most of the times, this happens if KeePass is installed in the *Programs* folder as this is a protected folder by default and requires elevated access rights.


If no write access is given, EarlyUpdateCheck tries to utilize [UAC](https://docs.microsoft.com/windows/security/identity-protection/user-account-control/how-user-account-control-works).  
A message is shown during the update process to inform you about this. If you confirm, the standard windows consent or credential prompt (cf. [UAC](https://docs.microsoft.com/windows/security/identity-protection/user-account-control/how-user-account-control-works) link) is shown.

![UAC info!](https://raw.githubusercontent.com/Rookiestyle/EarlyUpdateCheck/master/images/EarlyUpdateCheck%20One%20Click%20Update%20UAC.png)