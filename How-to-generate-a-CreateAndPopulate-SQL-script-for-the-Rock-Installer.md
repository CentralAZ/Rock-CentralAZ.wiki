1. Use Smartgit to set your current branch to the release that you want
2. Pull to get Latest
3. Open the Rock solution using Visual Studio
4. Change your connection string to RockRMS_NewDbName (delete this database if you already have it)
5. Use Package Manager Console and run Update-Database
6. Open Sql Server Management Studio (SSMS)

![Generate Scripts](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/tasks_generate_scripts.png)

![Select Advanced](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/advanced.png)

![Schema and Data](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/schema_and_data.png)