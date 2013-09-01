This is intended for internal use.  This page explains how official Rock-Update packages should be made and it also includes design notes and instructions regarding exporting pages, blocks, etc. from Rock.  This is for [Trello card #34](https://trello.com/c/E1f4xPzx) and [Trello card #133](https://trello.com/c/lDmdempX).

## Packaging Official Rock Updates

An official Rock udpate (v1.0.3 for example) will consist of two NuGet packages. One will have "`RockChMS`" as the Id, and the other will have a unique Id (such as `RockUpdate-1-0-3`).  The RockChMS package will simply have a dependency on the RockUpdate-* package, and the RockUpdate-* package will include any file items for that update/release/patch.

_Why_, you ask?  Why not just put all those items into the RockChMS package?  Because NuGet will remove all the items contained in the previous RockChMS package when it adds the new RockChMS package.  Therefore each package would then need to include **every** Rock file/item, and it couldn't just include a diff of the files that have changed since the last release.  With our approach, the RockChMS package will have a dependency on one RockUpdate-* package and then that package will include a dependency on the prior RockUpdate-* packages.  You can see these relationships in the following diagram:

[[Attachments/Exporting-and-Packaging/package-relationships.png]]

### RockChMS Package MetaData

TODO

### RockUpdate Package MetaData

TODO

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