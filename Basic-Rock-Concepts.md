# What is Rock?

Rock is a fully extensible, modular, application framework upon which the Rock Church Management System (ChMS) has been built.


# Rock Basics

Rock is primarily made up of three parts: Theme Layouts, Pages, and Blocks. Themes have layouts that control the placement and definition of content areas called "Zones" and also include the pieces that define the styling. Pages will usually have several blocks on them.  And Blocks are the fundamental, functional code-parts that make up an application, widget, control, module -- or whatever you like to call them.  Blocks are the parts that expose all the other things (such as people, campuses, groups, prayer requests, marketing ads, etc.) in Rock.

[[Attachments/Basic-Rock-Concepts/chip.png]]

When combined, Pages, Layouts and Blocks allow you to compose a powerful application. In fact, the ChMS parts of Rock are built using these very things. We like to say "Rock is built on Rock".

# Blocks

[[Blocks]] are usually small pieces of HTML and code (your custom ASP.NET User Controls) and are the fundamental, functional "building blocks" that make up your Plugin, widget, application or whatever you want to call it. They can include anything you want but they must inherit from the `Rock.Web.UI.RockBlock` class as shown in the following example which is using a Code Behind file.

_An example Block (ExampleTimeBlock.ascx):_

```aspx-cs
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="ExampleTimeBlock.ascx.cs" 
	Inherits="FakeCompany.Examples.ExampleTimeBlock" %>

<h2>An Example Block</h2>
The time is <asp:Literal ID="lTime" runat="server"></asp:Literal>
```

_The code-behind for the example Block (ExampleTimeBlock.ascx.cs):_

```csharp
using System;
using Rock.Web.UI;

namespace FakeCompany.Examples
{
    public partial class ExampleTimeBlock : RockBlock
    {
        protected void Page_Load( object sender, EventArgs e )
        {
            lTime.Text = DateTime.Now.ToShortTimeString();
        }
    }
}
```

# Theme Layouts

A Theme Layout is really just HTML. It's simply an ASP.NET Web Page (.aspx) that basically defines zero or more "Zones" where Blocks can reside, and it will also typically refer to css, javascript, and images. Theme Layouts can include just about anything you wish, but they must inherit from the Rock.Web.UI.RockPage class as shown in the following example.

_An example Theme Layout, Splash.aspx, which has a single Zone called "Content":_

```aspx-cs
<%@ Page Title="" ValidateRequest="false" Language="C#" AutoEventWireup="true" Inherits="Rock.Web.UI.RockPage" %>

<html>
<head id="Head1" runat="server">
    <meta charset="utf-8">
    <title></title>
    
    <!--[if lt IE 9]>
        <script src="<%# ResolveUrl("~/Themes/RockCms/Scripts/html5.js") %>" ></script>
    <![endif]-->

    <!-- Set the viewport width to device width for mobile -->
    <meta name="viewport" content="width=device-width" />

    <!-- Included CSS Files -->
    <link rel="stylesheet" href="<%# ResolveUrl("~/CSS/base.css") %>">
    <link rel="stylesheet" href="<%# ResolveUrl("~/CSS/cms-core.css") %>">
    <link rel="stylesheet" href="<%# ResolveUrl("~/CSS/grid.css") %>">
    <link rel="stylesheet" href="<%# ResolveUrl("~/Themes/RockCms/CSS/rock.css") %>">

    <script src="<%# ResolveUrl("~/Scripts/jquery-1.8.0.min.js") %>" ></script>
    <script src="<%# ResolveUrl("~/Scripts/jquery-ui-1.8.23.custom.min.js") %>" ></script>
    <script src="<%# ResolveUrl("~/Scripts/bootstrap.min.js") %>" ></script>
</head>
<body id="splash">
    <form id="form1" runat="server">
            <div id="content">
                <h1>Rock ChMS</h1>
                
                <div id="content-box" class="group">
                    <Rock:Zone ID="Content" runat="server" />
                </div>
            </div>
    </form>
</body>
</html>
```

Notice how that single `<Rock:Zone` with ID "Content" is defined in the layout.  Although not shown here, there is another kind of special control called `<Rock:PageTitle` that allows the page title to be set dynamically if needed.  Lastly, your layout can also use standard .NET master pages. They will work as you'd expect them to.

The recommended folder structure for any custom themes you create should be similar to the default RockChMS theme which has seven layouts (Default, Dialog, PersonDetail, PersonDetail2, Site, Splash, and TwoColumnLeft) as shown below.

_Sample folder structure for the RockChMS theme:_

```
\---Themes
    \---RockChMS
        +---Assets
        |   +---Fonts
        |   |       OpenSans-Regular-webfont.eot
        |   |       OpenSans-Regular-webfont.svg
        |   |       OpenSans-Regular-webfont.ttf
        |   |       OpenSans-Regular-webfont.woff
        |   |
        |   +---Images
        |   |       header-texture.png
        |   |       light-texture.png
        |   |
        |   +---Xslt
        |           AttributeValues.xslt
        |           AttributeValues_ValueFirst.xslt
        |           SubPageNav.xslt
        |
        +---CSS
        |       kendo-theme.less
        |       rock-boot.less
        |       rock-boot-responsive.less
        |       rock-bootstrap-variables.less
        |       rock-global-variables.less
        |       rock-theme.less
        |       rock-theme-responsive.less
        |
        +---Layouts
        |       Default.aspx
        |       Dialog.aspx
        |       Dialog.master
        |       Dialog.master.cs
        |       PersonDetail.aspx
        |       PersonDetail2.aspx
        |       Site.Master
        |       Site.Master.cs
        |       Splash.aspx
        |       TwoColumnLeft.aspx
        |
        +---Scripts
                html5.js
```

We recommend an Assets folder be used to store any fonts, icons and images your theme uses. Likewise, the CSS and Scripts folders would be used to store stylesheets and any JavaScripts (respectively).

# Pages

Ultimately, a page is what is displayed to Rock users.  A page will use a particular layout, and Blocks will be placed on that page directly or indirectly due to being placed into a layout zone.  See the [[Pages]] for more details.

[[Attachments/Basic-Rock-Concepts/s_NewPage.png]]