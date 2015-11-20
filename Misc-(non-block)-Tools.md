[[_TOC_]]

# Copy Prod to Test Environment

## Summary

These scripts make a copy of a production Rock environment by copying the filesystem (web folder) and database to a pre-configured "Test" environment. The environment is a local IIS and a remote SQL server. The local IIS has both the production Rock and a RockTest website. The remote SQL server has both a production RockDB and a RockDB_Test database.

> :warning: WARNING!!! WARNING!!! WARNING!!! :warning: 
This script does NOT disable Rock Jobs and it keeps your current Mandrill SMTP transport working as is.
This will be a big problem if you don't disable these things if your test system starts churning 
and starts sending emails out.  You have been warned.

## Environments and Setup

### Production
This preconfigured environment consists of:

1. The local IIS Rock website running in a local folder (`C:\inetpub\wwwroot\`)
   configured for two hosts (rock.yourdomain.com and rockweb.yourdomain.com)
2. A remote server (YOURSQLSERVER) running SQL 2012 database called "RockDB"

### Test Environment

This preconfigured environment consists of:

1. The local IIS website (RockTest) running in a local folder (`C:\inetpub\wwwroot-test\`)
   with its own (RockTest) application pool and configured for two hosts
   (rocktest.yourdomain.com and rockwebtest.yourdomain.com)
2. A remote server (YOURSQLSERVER) running SQL 2012 database called "RockDB_Test"

### Remote SQL Server

This is a regular MS SQL server with a folder that has the local script that performs the db operations.

### Scripts

Here are the files and folders you should have in your RockProdToTest folder:

```
\---RockProdToTest
    |   RockProdToTest.bat
    |   RockProdToTest.ps1
    |   RunAfterUpdate.bat
    |
    \---Assets
            theme.css
            web.ConnectionStrings.config
```

1. The RockProdToTest.bat which runs the powershell script.
2. The RockProdToTest.ps1 powershell script.
3. RunAfterUpdate.bat which checks your Rock theme.css and replaces it with the one that references the warning theme.
4. A local Assets folder with:
  4. theme.css (custom, includes orange warning borders)
  4. web.ConnectionStrings.config (which points to the RockDB_Test database)


And on the remote SQL server:
```
E:.
+---Backups
    \---RockTest
            RockDB_Test.bak  (this is where the backup will be placed)
            RockTestPrep.sql
```

1. The `E:\Backups\RockTest\` folder for backup data
2. The `E:\Backups\RockTest\RockTestPrep.sql` SQL script which does all the db backup, copy and update operations.


## What It Does

In a nutshell, the PowerShell script does the following:

	1. Deletes the old Test database backup (on the remote server)
	2. Runs the SQL script (on the remote server) which does the following:
		2.1 Backup [RockDB] to RockDB_Test.bak
		2.2 Drops any old [RockDB_Test] 
		2.2 Restores backup to [RockDB_Test]
		2.3 Updates [RockDB_Test] settings:
			2.3.1 OrganizationWebSite to http://rockwebTest.yourdomain.com/
			2.3.2 PublicApplicationRoot to http://rockwebTest.yourdomain.com/
			2.3.3 CommChannelServer to be 'localhost'
			2.3.4 CommChannelPort to 25
			2.3.5 CommChannelActive to True
			2.3.6 CommChannelUser to ''
			2.3.7 CommChannelPassword to ''
			2.3.8 CommChannelSSL to false
			2.3.9 SiteDomains from 'rock.yourdomain.com' to 'rockTest.yourdomain.com'
			2.3.10 SiteDomains from 'rockweb.yourdomain.com' to 'rockwebTest.yourdomain.com'
			2.3.11 UpdateServerUrl to http://update.rockrms.com/F/rockalpha/api/v2/
			2.3.12 NOT FINISHED - Deactivate any other Communication Transports
			
	3. Stops the Test website and application pool.
	4. Deletes the old Test website folder.
	5. Copies the rock website folder to the Test website folder.
	6. Copies the Rock theme.css to theme_orig.css in the Test website.
	7. In the Test website, replaces the connection string using the one in the Assets folder
	8. In the Test website, replaces the Rock theme.css using the one in the Assets folder
	9. Starts the Test website and application pool.

## Scripts

### RunAfterUpdate.bat
```
@echo off

echo.---------------------------------------------------------------------
echo.This is for use when the Rock Update has replaced the theme.css file.
echo.Therefore you might consider running this after you run a Rock Update
echo.on your test server.
echo.---------------------------------------------------------------------
echo.

set /p ReplaceTheme= Do you want to reset the alpha theme [y/n]?

if /i {%ReplaceTheme%} NEQ {y} (
   echo OK, quitting. 
   echo.
   pause
   exit /b
)

set Theme=C:\inetpub\wwwroot-test\RockWeb\Themes\Rock\Styles\theme.css

FOR /F "usebackq" %%A IN ('%Theme%') DO set size=%%~zA

echo.
echo.File size is %size%

if %size% GTR 500 ( 
   echo.
   echo %Theme% is greater than 500 bytes
   copy %Theme% C:\inetpub\wwwroot-test\RockWeb\Themes\Rock\Styles\theme_orig.css 
   copy Assets\theme.css %Theme%
) else (
   echo.
   echo Because the %Theme% 
   echo is less than 500 bytes I'm not going to replace it.
   echo (I'm assuming you basically made a mistake in saying yes.)
)

echo.
pause
```