This is intended for internal use.  This page explains how official Rock-Update packages should be made and it also includes design notes and instructions regarding exporting pages, blocks, etc. from Rock.  This is for [Trello card #34](https://trello.com/c/E1f4xPzx) and [Trello card #133](https://trello.com/c/lDmdempX).

## Packaging Official Rock Updates

An official Rock update (v1.0.3 for example) will consist of two NuGet packages. One will have "`RockChMS`" as the Id, and the other will have a unique Id (such as `RockUpdate-1-0-3`).  The RockChMS package will simply have a dependency on the `RockUpdate-`* package, and the `RockUpdate-`* package _contents_ will include any file items for that update/release/patch.

> _Why_, you ask?  Why not just put all those items into the `RockChMS` package?  Because NuGet will remove all the items contained in a previous package's contents when it updates a package.  Therefore each package would then need to include **every** Rock file/item, and it couldn't just be a diff of the files that have changed since the last release.  This is also why each update package must be uniquely named (Id).

With our approach, the `RockChMS` package will have a dependency on one `RockUpdate-`* package and then _that_ package will include a dependency on the immediate/prior `RockUpdate-`* package, all the way back to the first update.  You can see these relationships depicted in the following diagram:

[[Attachments/Exporting-and-Packaging/rock-package-chain.png]]

As time goes on, a Rock installation will be comprised of a single `RockChMS` package and all the delta/patch packages that lead up to that release.  Once installed the packages will be found inside the App_Data\packages folder (as defined in the `WebProjectManager` classes `GetWebRepositoryDirectory()` method.

So, the NuGet package metadata for a couple of updates might look something like this:

[![Caption](Attachments/Exporting-and-Packaging/s_rock-package-metadata.png)][img1]
[img1]: Attachments/Exporting-and-Packaging/rock-package-metadata.png

The RockUpdate **block** handles the update process.

> NOTE: NuGet packages with the Id of "RockChMS" or RockUpdate*" will be hidden in any other locations that list Rock packages (such as the PluginManager block).

**Regarding Uninstall**

Because Rock packages may occasionally contain embedded migrations inside the Rock.dll, it would be quite difficult to support a back-out or restore-to-previous-version type of system.


### Major, Minor, Patch Release

As mentioned in the [semantic versioning specification](http://semver.org), "patches" and "minor" releases should always be backward compatible.  A "major" release should only occur when Rock runs into the situation where backwards compatibility cannot be maintained.  Because of this, we need to put safe guards into the RockUpdate block to prevent a user simply from attempting to do a 'simple update' to a greater major version number (for example, from version 1.x.x to version 2.x.x or greater).

There should be no problems using this RockUpdate block approach to upgrade any minor or patch release of Rock.

The official "product version" of Rock should be noted inside the `AssemblyInfo.cs`.  This is the friendly name of the release/patch that the user sees on certain pages.

```csharp
    [assembly: AssemblyInformationalVersion( "Rock 0.0.1 alpha" )]
```

### RockChMS Package MetaData

* **Id:** - This must always be "RockChMS"
* **Version:** - This is the [semantic version](http://semver.org/) of the release.
* **Title:** - This should be a friendly name for the release (if any; otherwise Rock ChMS will suffice).
* **Summary/Description:** - This will be displayed to the user so they can understand more about the release.
* **Release notes:** - These will be displayed immediately following the install (if successful).
* **Dependencies:** - This should refer to the corresponding RockUpdate* package.

### RockUpdate Package MetaData & Package Contents

* **Id:** - This should be something that _starts with_ "RockUpdate".  The Id for each update should be unique unless you intend on it completely replacing the previous update.
* **Version:** - This is largely unused at this point, but it may make sense to simply use the same versioning as the corresponding RockChMS package.
* **Title:** - unused.
* **Package contents:** - the Rock.Version.DLL should always be included in the `lib` folder along with any other assemblies required with the release/patch.  All other content should be included under the NuGet `content` folder.

### Steps for Creating a Rock Update

I believe these will be the high level steps we'll need to follow when creating an official update:

1. git pull.
2. update the Rock.Version assembly with the official version name/number.
3. commit/tag the branch.
4. get list of all files added/changed since last tag.
5. create new nuget package with Id RockUpdate-#.#.# (or RockUpdate-#.#.#.#) with contents from previous step.
6. create new version of `RockChMS` package with dependency on previous step's package Id.
7. publish RockUpdate-#.#.# and then new version of RockChMS package to our 'update server' (currently http://quarry.rockchms.com/)


## Simple "Throw Away" Packaging for Export/Import

A simple mechanism for exporting a page (and it's child pages) along with all the corresponding blocks will create a "throw away" package.  That package can then be imported into another page in Rock (on the same server or another Rock server). 

### Exporting

* Step 1 - On the page properties, choose the "Export/Import" tab and optionally uncheck 'include all child pages' and press the "Export" button.
* Step 2 - The package is sent to the user and they are prompted to save the RockPages.nupkg file to their desktop.

### Importing

* Step 1 - On the page properties, choose the "Export/Import" tab and click the browse-to-file button to choose a package (.nupkg) file.
* Step 2 - Press the import button.

## Advanced, Re-usable Packaging

Another system will allow for the packaging and re-packaging of a page, it's child pages, corresponding blocks, and corresponding related files (images, scripts, etc.).

### Exporting

* Step 1 - On the Package Manager page, select the "Package Exporter" tab.
* Step 2 - Select a page to export, one or all of its child pages, and one or more blocks on those pages ([draft sketch](https://trello-attachments.s3.amazonaws.com/4f996b92d4797c50601ea54d/50d0986a5258403e3d00cb0f/be6eaf273b448ebe64b5390184f4aa3c/page-export-step1.gif))
* Step 3 - Select files (by convention we'll pre-select any Scripts, Assets, CSS folders inside the BlockType's folder ([draft sketch](https://trello-attachments.s3.amazonaws.com/4f996b92d4797c50601ea54d/50d0986a5258403e3d00cb0f/ec88b1275a9759263d9cdda81ab6d7da/page-export-step2.gif))
* Step 4 - Name your export for saving ([draft sketch](https://trello-attachments.s3.amazonaws.com/4f996b92d4797c50601ea54d/50d0986a5258403e3d00cb0f/756356f5588090f64fa269083e625314/page-export-step3.gif))

#### Export Save

During the last step of an export, a manifest specification of what is being exported will be stored for later use/re-use in the [form of a .nuspec](http://docs.nuget.org/docs/reference/nuspec-reference) file.  (_This is very useful when creating new versions of a package, etc., but perhaps this shouldn't be requirement for exporting stuff from Rock?_)  The exported data (the _virtual_ pages, block metadata, block content, security/auth, etc.) is stored in an export.json data file.

Lastly, the "package" (all their stuff) will be pushed to the client's browser for saving (and subsequently sharing with others?).

> With a little more coding, we envision that one might also be able to "publish" this to a nuget gallery immediately after exporting.  Also we think a person should be able to re-export using the previously saved `.nuspec` package manifest with very few clicks.

The NuGet library includes a NuGet.PackageBuilder class which is useful for creating the package and the manifest file.

#### Filesystem Location

The exported stuff will be (optionally?) stored under a `App_Data/ExportedPackages/` folder, inside a folder named using the `packageId + version` as illustrated here:

```
App_Data
    +---ExportedPackages
    |   \---MyExportedStuff.1.0.0
    |           export.json
    |           MyExportedStuff.1.0.0.nuspec
    |
    \---packages
            AFakeLibrary.1.0.0.nupkg
            ANeedyPackage.1.0.0.nupkg
```

> Note: Installed packages (aka "Plugins") are written to the `App_Data/packages` folder by NuGet used by our PluginManager, however, packages imported using this reusable export/import system should not be listed here nor maintained via nuget as an officially "installed" package.

The folders under ExportedPackages could be deleted without any problems except that it would not be possible to re-export the package without walking through the entire process again. 

#### Example *.nuspec File

The `.nuspec` file retains *ONLY* _references_ to source files which are relative file paths. Therefore it will not be useful for anyone to try to maintain actual _package source code versioning_ using this system.  (_We believe attempting to handle this is probably out of scope for the requirements of the export system, but could possibly be done by making a copy of all referenced files/folders too._)  However, because the `export.json` data-file is also being stored under the `ExportedPackages/<packageId>.<version>/` folder, it is basically version controlling the data.

This is an example of a `.nuspec` file which would be saved into a ExportedPackages/MyExportedStuff.1.0.0/ folder:

```xml
<?xml version="1.0" encoding="utf-16"?>
<package xmlns="http://schemas.microsoft.com/packaging/2010/07/nuspec.xsd">
    <metadata>
        <id>MyExportedStuff</id>
        <version>1.0.0</version>
        <title/>
        <authors>NickA, JasonO</authors>
        <owners />
        <summary>This is the summary</summary>
    </metadata>
    <files>
        <file src="export.json" target="App_Data\temp\export.json" />
        <file src="..\..\Plugins\MyChurch.com\CoolPackage\BlockA.ascx" target="Plugins\MyChurch.com\CoolPackage\BlockA.ascx" />
        <file src="..\..\Plugins\MyChurch.com\CoolPackage\BlockA.ascx.cs" target="Plugins\MyChurch.com\CoolPackage\BlockA.ascx.cs" />
        <file src="..\..\Plugins\MyChurch.com\CoolPackage\Assets\Images\logo.gif" target="Plugins\MyChurch.com\CoolPackage\Assets\Images\logo.gif" />
        <file src="..\..\Plugins\MyChurch.com\CoolPackage\Assets\Xslt\trans.xslt" target="Plugins\MyChurch.com\CoolPackage\Assets\Xslt\trans.xslt" />
        <file src="..\..\Plugins\MyChurch.com\CoolPackage\Scripts\mylib.js" target="Plugins\MyChurch.com\CoolPackage\Scripts\mylib.js" />
    </files>
</package>
```

### Importing

TBD