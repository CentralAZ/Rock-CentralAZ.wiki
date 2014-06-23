1. Use Smartgit to set your current branch to the release that you want
2. Pull to get Latest
3. Open the Rock solution using Visual Studio
4. Change your connection string to RockRMS_NewDbName (delete this database if you already have it)
5. Use Package Manager Console and run Update-Database
6. Open Sql Server Management Studio (SSMS)
7. Right click on your RockRMS_NewDbName database and select Tasks | Generate Scripts...

![Generate Scripts](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/tasks_generate_scripts.png)

8. Click next until you see this screen, then click 'Advanced' 

![Select Advanced](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/select_advanced.png)

9. Change 'Types of data to script' to 'schema and data' and click OK
![Schema and Data](Attachments/How-to-generate-a-CreateAndPopulate-SQL-script-for-the-Rock-Installer/schema_and_data.png)

10. Click Next until done then click Finish

11. Email resulting script to Rock Installer developer