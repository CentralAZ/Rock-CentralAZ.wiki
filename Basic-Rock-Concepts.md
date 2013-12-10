# What is Rock?

Rock is a fully extensible, modular, application framework upon which the Rock Church Management System (ChMS) has been built.


# Rock Basics

Rock is primarily made up of three parts: Theme Layouts, Pages, and Blocks. Themes give the pages structure and styling. They have "Layouts" that control the placement of content areas called "Zones". Pages will typically have several blocks that reside inside the zones.  And Blocks are the fundamental, functional code-parts that make up an application. Still confused? Don't worry we'll talk about each in more detail below.

[[Attachments/Basic-Rock-Concepts/chip.png]]

When combined, Pages, Layouts and Blocks allow you to compose powerful applications. In fact, the ChMS parts of Rock are built using these very things.

# Blocks

[[Blocks]] are usually small pieces of HTML and code (aka user-controls in ASP.NET speak) and are the fundamental, functional "building blocks" of your application. They can include anything you want but they must inherit from `Rock.Web.UI.RockBlock` as shown in the following example.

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

A Theme Layout is really just HTML. It's simply an ASP.NET Web Page (.aspx) that basically defines zero or more "Zones" where Blocks can reside. Theme Layouts can include just about anything you wish, but they must inherit from the `Rock.Web.UI.RockPage` class (or `Rock.Web.UI.RockMasterPage` for `.master` pages) as shown in the following example.

An example Theme Layout called Simple.aspx, which has a single Zone called "Main":

```aspx-cs
<%@ Page ValidateRequest="false" Language="C#" AutoEventWireup="true" Inherits="Rock.Web.UI.RockPage" %>

<html>
<head id="Head1" runat="server">
    <meta charset="utf-8">
    <title>Simple</title>
    
    <script src="<%# ResolveRockUrl("~/Scripts/modernizr.js") %>" ></script>

    <!-- Set the viewport width to device width for mobile -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Included Theme CSS Files -->
    <link rel="stylesheet" href="<%# ResolveRockUrl("~~/Styles/bootstrap.css") %>"/>
    <link rel="stylesheet" href="<%# ResolveRockUrl("~~/Styles/theme.css") %>" />

    <!-- Included Rock standard Icon -->
    <link rel="shortcut icon" href="<%# ResolveRockUrl("~/Assets/Icons/favicon.ico") %>">

</head>
<body id="splash">
    <form id="form1" runat="server">
	<main class="container">
            <h1>Rock ChMS</h1>
             <div class="row">
                <div class="col-md-12">
                    <Rock:Zone Name="Main" runat="server" />
                </div>
            </div>
        </main>
    </form>
</body>
</html>
```

Notice how that single `<Rock:Zone` with Name "Main" is defined in the layout.  Although not shown here, there is another kind of special control called `<Rock:PageTitle` that allows the page title to be set dynamically if needed.  Lastly, your layout can also use standard .NET master pages. They will work as you'd expect them to.

More details about these things be found on the [[Creating a Theme]] page.

# Pages

Ultimately, the "page" is what is displayed to Rock users.  A page will use a particular layout, and Blocks will be placed on that page directly or indirectly due to being placed into a layout zone.  See the [[Pages]] for more details.

[[Attachments/Basic-Rock-Concepts/s_NewPage.png]]

>NOTE: Unlike a static website, "pages" do not physically reside on the web server's filesystem. Pages only exist in the database as a virtual linkage of theme and blocks.