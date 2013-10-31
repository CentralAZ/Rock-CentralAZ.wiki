This tutorial takes what you learned in the [[first tutorial|building-a-hello-world-block]] a bit further and shows you how to fetch and display some data from Rock.

## Step 1

Let's create a new block but this time let's keep the code (.ascx.cs) separated from the markup (.ascx). Select your "com.`mydomain`" folder under the Plugins folder and then right click it and select "Add New Item". Next choose "Web User Control" and make sure the checkbox for "Place code in separate file" is checked and name it `HelloWorldFetchingData.ascx`.

[[Attachments/block-tutorial-fetching-data/s_AddWebUserControl2.png]]

## Step 2a

Now let's clean up the namespace stuff. Edit the `HelloWorldFetchingData.ascx` file and change the `Inherits="Plugins_com..."` to `Inherits="com.<mydomain>.Tutorials.HelloWorldFetchingData"`.

```aspx-cs
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="HelloWorldFetchingData.ascx.cs"
   Inherits="com.CodersForChrist.Tutorials.HelloWorldFetchingData" %>
```

We've added "Tutorials" into the namespace to show you how you can organize your projects.

## Step 2b

Edit the `HelloWorldFetchingData.ascx.cs` (note the .cs) file and wrap the class in a `namespace com.<mydomain>.Tutorials` block, change your classname to `HelloWorldFetchingData` and then change it to inherit from the base class called `RockBlock`.

Your code will look something like this:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

using Rock.Web.UI;

namespace com.CodersForChrist.Tutorials
{
    public partial class HelloWorldFetchingData : RockBlock
    {
        protected void Page_Load( object sender, EventArgs e )
        {

        }
    }
}
```

> NOTE: You'll need to add the line `using Rock.Web.UI;` for Visual Studio to resolve the RockBlock class.

## Step 3a - markup

Let's make this block get a list of all people in the database.  Before we add the code to do that, let's add a [[Rock:Grid|UI-Toolkit#rockgrid]] UI control so we have a place to put the list of people.  Add this to the *.ascx file:

```aspx-cs
<Rock:Grid ID="gPeople" runat="server" AllowSorting="true">
    <Columns>
        <asp:BoundField DataField="FirstName" HeaderText="First Name" />
        <asp:BoundField DataField="LastName" HeaderText="Last Name" />
    </Columns>
</Rock:Grid>
```

This grid has two columns.  One for the person's first name and one for their last name.

## Step 3b - code behind

Now we can add some code into the Page_Load method to go and fetch the people data.  We'll use a new `PersonService()` to get a list of people and then set that list of items to the data-source of our people grid:

```csharp
   using Rock.Model;
   //...

    protected void Page_Load( object sender, EventArgs e )
    {
            var items = new PersonService().Queryable().ToList();
            gPeople.DataSource = items;
            gPeople.DataBind();
    }
```

> NOTE: Don't forget to call the grid's DataBind() method because that's the magic that actually binds our data source to the grid.

## Go Look

If you add that block to a page (see the [[first tutorial|building-a-hello-world-block]] if you forgot) you should see a grid with all your people listed.

[[Attachments/block-tutorial-fetching-data/fetching-data-person-grid.png]]

>NOTE: If you don't see anyone listed, you might want to add some fake people data to your database. The dev team included a SQL script in the `Dev Tools\Sql` folder called `Populate_Plethora_of_Person_wRandomNames.sql` which will create 100k random people in your database. **WARNING** - Make sure you don't accidentally run this in a real server!