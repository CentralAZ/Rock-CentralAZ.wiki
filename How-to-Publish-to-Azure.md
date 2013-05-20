Here are the steps I took to get Rock running on Azure.  This is not to say there is not another path, but only that _this was the path I took_ after several other attempts.

## Manual / Non-Source Control Setup

0. Install a Windows Azure SDK 
1. Azure -> Add new website "CUSTOM CREATE":
    1. Page 1 - Create Web Site
       1. URL: **rockchms**
       2. DATABASE: **Create a new SQL database**
       3. DB CONNECTION STRING NAME: "**RockContext**"
       4. Next.
    2. Page 2 - Specify database settings
        1. NAME: rockchmA8V3QtxcL (was default)
        2. SERVER: **New SQL database server**
        3. SERVER LOGIN NAME: **RockUser**
        3. SERVER LOGIN PASSWORD: ***************
        4. Complete.
2. Azure, select website (to see dashboard)
    1. click "Download the publish profile"
    2. click CONFIGURE tab, add "`;MultipleActiveResultSets=true`" to connection string as per [StackOverflow](http://stackoverflow.com/questions/12690453/sql-azure-getting-an-error-there-is-already-an-open-datareader-associated-wit).
3. VS, edit web.config 
    1. change `key="AutoMigrateDatabase"` value to "True"
4. VS, edit web.connectionStrings.config
   1. Update RockContext with database connection string from earlier step (must also include "`;MultipleActiveResultSets=true`").
5. VS, Right click RockWeb, and choose "Publish Web Site"
    1. Import profile (one-time)
    2. Publish
    3. Ignore the website error (because web.connectionStrings.config file is missing).
6. VS, Right click web.connectionStrings.config and choose "Publish web.connectionStrings.config".
7. Done. Window loads with working Rock in Azure.