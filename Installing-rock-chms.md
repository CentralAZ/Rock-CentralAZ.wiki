There are a few ways to "install" Rock.  If you're a developer, you may want to jump down to the section "For Developers" below.

# For Non-Developers

> TODO:  Put the beta installer in a public place.

Download the Rock installer and drop into the "webroot" in your hosted plan's control panel.  Enter the link to the installer in your web browser.  Click the start button.

# For Developers

These are instructions meant for _developers_ to setup Rock-ChMS in their local dev environment.  You'll also need to make sure you've met the [[requirements|Rock-Requirements]].  We also did a [[walk-through-presentation|http://refreshcache.github.com/presentations/2012/HTML/RC2012-NickA-RockDevWorkshop101/]] at RefreshCache 2012.

## Step 1
Clone the [[Rock-ChMS|https://github.com/SparkDevNetwork/Rock-ChMS]] repo or download [the an older Rock website zip file here](https://github.com/SparkDevNetwork/Rock-ChMS/archive/develop.zip), and then unzip it.

## Step 2
Create an empty "RockChMS" database on your local system with a default user (owner) of "RockUser". When you run ```Update-Database``` (described below), the EF framework will create all the needed tables and data.

## Step 3
If it does not exist, create an empty web.ConnectionStrings.config file under your RockWeb project. Add a `connectionStrings` section for a RockContext with the password you created in step 2:

```xml
<?xml version="1.0"?>
<connectionStrings>
    <add name="RockContext" connectionString="Data Source=localhost; Initial Catalog=RockChMS;
        User Id=RockUser; password=<PASSWORD>; MultipleActiveResultSets=true"
        providerName="System.Data.SqlClient" />
</connectionStrings>
```

> Replace `<PASSWORD>` with the one you created in the Database step above.

If you are developing using the newer SQL Server 2012 LocalDB Edition, you can use the following connection string:

```xml
<?xml version="1.0"?>
<connectionStrings>
  <add name="RockContext" connectionString="Server=(localdb)\v11.0; Initial Catalog=RockChMS;
  Integrated Security=true; MultipleActiveResultSets=true" providerName="System.Data.SqlClient" />
</connectionStrings>
```

## Step 4
Start Visual Studio and open the Package Manager Console window and run ```Update-Database``` as shown below. _Make sure that the Start-up project for your solution is set to RockWeb and your Default project in the package manager is set to **Rock** as shown here in this screenshot._

[[Attachments/Installing-rock-chms/s_PackageManagerConsole.png]]

Once you do this, your RockChMS database will have all the required 
tables and initial seed data required to be able to run Rock as the 
Administrator user.

### Pulling Rock Updates
> In the event that you pull down the lastest `develop` branch of Rock, you will probably need to run the ```Update-Database``` command again.  This is needed in order to synchronize your development database with the changes that have been made to the core project.

## Step 5
Press F5 to launch Rock in Debug mode and then login to rock using the 
default administrator login (admin) and password (admin).

# Play Data?

You can create your own stuff as you wish, but if you want to play around with Rock using some fake test data there are some SQL scripts in the `Dev Tools\Sql` folder that you can run which populate various tables with data.  **WARNING**: Don't run them in your actual, production Rock database unless you want a real mess on your hands.  I don't even know if it's wise to run them multiple times, so I would not do that either.  I might recommend you try executing the following in this order:

1. Populate_Plethora_of_Person_wRandomNames.sql
2. Populate_Groups.sql
3. Populate_Three_Families.sql
3. Populate_WorkflowTypeAndCategory.sql
4. Populate_Checkin_Data.sql
5. Populate_DataViewCategory.sql
6. Populate_ReportCategory.sql
7. Populate_MarketingCampaignAds.sql
8. Populate_Financials.sql

> **Warning For Developers:** If you run these, a future database migration (Update-Database) may fail because it may not expect various data to exist in the db.  All that means is you'll need to start with a fresh database when you run the migrations.