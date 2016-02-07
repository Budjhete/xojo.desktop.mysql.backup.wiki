# Welcome to the xojo.desktop.mysql.backup wiki!

## How to install

* Copy the MySQL_Backup.xojo_code CLASS into your project
* Made an instance of this class on your window
* Connect to  your database and pass it to the instance

`dim myDB as MySQLCommunityServer`

`do your connection...`

`mMySQL_Backup.mDatabase = yourdb`

* Call the method BackupNow on your instance.

`mMySQL_Backup.BackupNow`

if you need more details please [email me](mailto:etienne@kanjo.ca)

PS : you can see the exemple project xojo.desktop.mysql.backup.xojo_project