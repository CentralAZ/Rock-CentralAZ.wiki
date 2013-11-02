Let's walk through an example to see how easy it is to create a simple block and add it into a page.

## Step 1

Create a "com.`mydomain`" folder under the Plugins folder, then right click it and select "Add New Item". Next choose "Web User Control", uncheck the "Place code in separate file" checkbox and give it the name `HelloWorld.ascx`.

> TODO: Update screenshot to show proper filepath (i.e. C:\Misc\Rock-ChMS\RockWeb\Plugins\com.`mydomain`\)

[[Attachments/Building-your-first-custom-block/AddWebUserControl.png|frame|alt=Figure: Choose Web User Control and name it HelloWorld.ascx]]

## Step 2

Add the `Inherits="Rock.Web.UI.RockBlock"` string in the first Control line and type your Hello World as HTML as shown below. (Note: If you did not uncheck the "Place code in separate file" in the previous step then you're using a code-behind file, `HelloWorld.ascx.cs`, and you'll need to change the inheritance in the *.cs file instead.)

_The complete HelloWorld.ascx block:_

```aspx-cs
<%@ Control Language="C#" ClassName="HelloWorld"  Inherits="Rock.Web.UI.RockBlock"%>

<h2>Hello World</h2>
```

## Step 3

Open Rock ChMS (in Visual Studio press F5) and log in as an Administrator. Next, navigate to a test page and then choose the "Page Zones" icon (<i class="gl-columns"></i>[[Attachments/Adding-Pages-and-Blocks/page-zones-icon.png]]) from the toolbar in the bottom right corner. This is how you add Blocks to the Zones on a page. Select the Content zone's Zone Blocks as shown here:

[[Attachments/Building-your-first-custom-block/EditAZonesBlocks.png|frame|alt=Figure: Editing the zones on a page]]

## Step 4

Select the Add New button from the dialog box that appears. Doing this will list all registered blocks and register any new blocks, including the new HelloWorld block you just created.
[[Attachments/Building-your-first-custom-block/AddBlockToAZone.png|frame|alt=Figure: Adding a block to a page zone]]

Select your HelloWorld block type from the dropdown list, give it a name on this page, then press Save then Done.

[[Attachments/Building-your-first-custom-block/AddBlockToAZone2.png|frame|alt=Figure: Adding a block to a page zone]]

## Done!

Once the page is refreshed, an instance of your block will appear on the page.
[[Attachments/Building-your-first-custom-block/HelloWorldFinalStep.png|frame|alt=Figure: A page showing an instance of your HelloWorld block]]