This tutorial continues from the [[third tutorial|Block-Tutorial-Configurable-Blocks]] and shows you how to link your block to blocks on other pages.

## Do Something When I Click It

It sure would be nice if it go to the person's details when I click on their name, right?  You could always just write more code, but why would you when you've got Rock Blocks?  Let's just wire up our block so that it goes to the correct page when someone clicks on a row.

## Step 1 - add an event handler to the grid

Add a event named "gPeople_RowSelected" for the `OnRowSelected` property of the grid.  Also, let the grid know that the `Id` property represents the key/identifier for the item in each row by adding `DataKeyNames="Id"`.  We'll use the row's key value when we handle the OnRowSelected event in our code.

```aspx-cs
<Rock:Grid ID="gPeople" runat="server" AllowSorting="true" OnRowSelected="gPeople_RowSelected">
```

## Step 2 - handle that event in code

Now we can write the code to do something when a particular row is clicked.  Since Rock already has a page (and a named route) for viewing a person's details, all we need to do is get the person's Id (for the selected row) and redirect to the route.

```csharp

    protected void gPeople_RowSelected( object sender, RowEventArgs e )
    {
        int personId = (int)e.RowKeyValues["Id"];
        Response.Redirect( string.Format( "~/Person/{0}", personId ), false );

        // this remaining stuff just prevents .Net from quietly throwing ThreadAbortException
        Context.ApplicationInstance.CompleteRequest();
        return;
    }
```

That's all there is to it!

