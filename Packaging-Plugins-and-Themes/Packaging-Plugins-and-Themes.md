Package your theme or plugin using the [NuGet Package Explorer](http://nuget.codeplex.com/downloads/get/clickOnce/NuGetPackageExplorer.application).

## Getting your Quarry Publish API Key

You will need your publish API key if you want to use the NuGet Package Explorer to publish directly to quarry.rockchms.com.  **Create an account on the quarry server and fetch your key from your profile page**.

![Your-API-Key](Attachments/Packaging-plugins-and-themes/s_Your-API-Key.png)

## Steps for Packaging a Theme

1. Start the NuGet Package Explorer(NPE) and select 'Create a new package'.
2. Edit the Metadata and fill out
 * the permanent **Id** for your package
 * **Version** (please use [Semantic Versioning](http://semver.org/))
 * the **Icon Url** should be a 128x128 jpg/png thumbnail representing your package
 * your **Author** username, a **Description** and one or two appropriate Tags (use _theme_ since it's a theme)
3. From the menu, select Content to add a 'Content Folder' and...
 * under the content folder, add folder called "Themes" (exactly named).
 * under Themes, add your custom theme folder (you can drag and drop it under the Themes folder you just created.)
  ![Theme Package Example](Attachments/Packaging-plugins-and-themes/example.png)

4. Save the Metadata (.nuspec) and the package (.nupkg) files
5. Publish the theme package file at [quarry.rockchms.com](http://quarry.rockchms.com)


> **IMPORTANT**: If you ever create a new version of your package, 
you **MUST** keep the same Id and then increment the version number as specified in the [Semantic Versioning](http://semver.org/) standard.

> NOTE: Full 'Nuspec' reference specification can be [seen on their docs site](http://docs.nuget.org/docs/reference/nuspec-reference).

## Steps for Packaging a Dataless Plugin

A plugin is simply a collection of one or more blocks with corresponding image, css, and JavaScript assets.  There are two types of Plugins: one that has "data" _(think SQL)_ associated with it and the other which does not.  Dataless plugins can be shared today using Rock's Plugin Manager; however plugins which need some persisted SQL data are not quite ready for use with Rock's Plugin Manager.

> We're working on a convention that will provide you (the plugin developer) a mechanism to automatically execute your SQL on install and upgrade, but we're just not ready yet.  The convention will probably include a "sql" folder with a `<version>` subfolder for each version of the plugin.  Example `sql\1.0.0\up.sql` and `sql\1.0.0\down.sql` Where the `up.sql` will be called when upgrading to that version and the `down.sql` will be called when removing that version.

As it turns out, creating a dataless Plugin package is nearly identical to creating a Rock Theme.  The only real difference is in step 3 instead of a _Themes_ folder you will create a _Plugins_ folder under the content folder.  Under the Plugins folder you will create a custom folder to hold your blocks, assets, etc.

1. Start the NuGet Package Explorer(NPE) and select 'Create a new package'.
2. Edit the Metadata and fill out:
 * the permanent **Id** for your package
 * **Version** (please use [Semantic Versioning](http://semver.org/))
 * the **Icon Url** should be a 128x128 jpg/png thumbnail representing your plugin
 * your **Author** username, a **Description** and one or two appropriate tags
3. From the menu, select Content to add a 'Content Folder' and...
 * under that content folder, add a folder called "Plugins" (exactly named)
 * under that Plugins folder, add the name of your organization's domain (in reverse naming; org.company) as described in the [[Naming Conventions]]
 * under that folder, add your custom package's folder (you can drag-and-drop it in)
  ![Plugin Package Example](Attachments/Packaging-plugins-and-themes/example-plugin.png)

4. Save the Metadata (.nuspec) and the package (.nupkg) files
5. Publish the package file at [quarry.rockchms.com](http://quarry.rockchms.com) or via the NPE using the File > Publish.
   ![NPE Publish Dialogue](Attachments/Packaging-plugins-and-themes/npe-publish-package-example2.png)

> **IMPORTANT**: If you ever create a new version of your package, 
you **MUST** keep the same Id and then increment the version number as specified in the [Semantic Versioning](http://semver.org/) standard.