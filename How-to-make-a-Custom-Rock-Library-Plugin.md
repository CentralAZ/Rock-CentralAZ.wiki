This will show how to make a simple Custom Rock Library Plugin that can be used to extend the functionality of the core Rock system, without needing to change any code in the core.

### Prerequisites 
+ Proficiency in C# and a familiarity with Entity Framework.
+ An installation of Rock, either from the Rock Installer or by building the Rock core in your development environment (see [[Installing Rock ChMS]])
+ A version of Rock with Entity Framework 6.0.
+ The [[Rock Requirements]]

### Prepare your Development Environment
+ Create a new folder for your custom Solution.  
    + Name your folder using the Rock [[naming conventions]]
    + For example
        + c:\projects\mychurch-rock\ as the solution folder of your custom project(s)
        + c:\projects\mychurch-rock\MyCustomProject\ as the folder for your Custom Rock Library Plugin project
    + Optional: Now would also be a good time to implement some sort of Source Control for your code.  For example, you could use http://github.com, create an account and make a repository for your project.  
+ Install Rock
 + Install Rock to c:\projects\mychurch-rock\RockWeb\ 
  + Since we aren’t changing the Rock Core, just use the regular Rock Installer
  + When prompted for the Database connection string, make sure you choose one for your development environment (not production)
  + For more details, see [[Installing Rock ChMS]]

### Create new Visual Studio Solution
+ Using Visual Studio, create a new Class Library project
    + Choose C:\Projects\mychurch-rock\ as the Location, and name your Library in the format of com.mychurch.<name>.  For example: com.mychurch.MyFirstRockLibrary


### todo...

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Start-Install.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Add-Existing-Website-1.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Add-Existing-Website-2.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Add-RockDll.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/AddNewProject.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/AddProjectDllToRockWeb-Add.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/AddProjectDllToRockWeb.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/DbContext.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/EditConfigurationClass.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/EnableMigrations.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/FirstMigration_DbMigration.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Linq-PotluckDinners.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Manage-NuGet-Packages.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Now-your-solution-tree.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/PotluckDinnerList_ascx.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/PotluckDinnerList_ascx_cs.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/PotluckDinner_cs.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/PotluckDish_cs.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/RockCoreConfiguration.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/SaveChanges.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Set-your-default-Namespace.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/SetupEntityFrameworkMigrations.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/SqlServerMigrationTable01.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/SqlServerMigrationTable02.png)

![Install](Attachments/How-to-make-a-Custom-Rock-Library-Plugin/Update-Database.png)