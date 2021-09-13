# Evolution skin 
**Step 1**  
Login Directadmin and click on plugin manager  
![Login Directadmin and click on plugin manager](https://www.modmaster.pro/external-picture/backup-manager/modmaster-install-plugin-step1.png)  
  
**Step 2**  
Click Add  
![Click Add](https://www.modmaster.pro/external-picture/backup-manager/modmaster-install-plugin-step2.png)  
  
**Step 3**  
Enter password and click install  
![Enter password and click install](https://www.modmaster.pro/external-picture/backup-manager/modmaster-install-plugin-step3.png)  
Use the link:  
https://download.modmaster.pro/directadmin/backup_manager/backup_manager.tar.gz  
Enter password and click install  
  
**Step 4**  
Click configure  
![Click configure](https://www.modmaster.pro/external-picture/backup-manager/modmaster-install-plugin-step4.png)  
  

  
# Enhanced skin  
1. First login to your DirectAdmin with admin permissions and click on “Plugin Manager”
![DirectAdmin plugin manager](https://download.modmaster.pro/directadmin/backup_manager/images/DirectAdminPluginManager.png)
2. Enter the URL location where the plugin can be downloaded
https://download.modmaster.pro/directadmin/backup_manager/backup_manager.tar.gz
3. Enter you DirectAdmin password ( admin permissions password ) and click on “Add Plugin”
![DirectAdmin plugin manager](https://download.modmaster.pro/directadmin/backup_manager/images/DirectAdminPluginManagerEnterData.png)
4. Go to DirectAdmin “Home” and click on “Backups Manager Admin” and create your setting.
![DirectAdmin plugin manager](https://download.modmaster.pro/directadmin/backup_manager/images/DirectAdminHomeNew.png)


# cli 

`wget https://download.modmaster.pro/directadmin/backup_manager/backup_manager.tar.gz`  
`mkdir -p /usr/local/directadmin/plugins/backup_manager`  
`tar zxf ./backup_manager.tar.gz  -C /usr/local/directadmin/plugins/backup_manager`  
`/bin/sh /usr/local/directadmin/plugins/backup_manager/scripts/install.sh`

