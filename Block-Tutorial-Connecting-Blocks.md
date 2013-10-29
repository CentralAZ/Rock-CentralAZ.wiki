This tutorial continues from the [[third tutorial|Block-Tutorial-Configurable-Blocks]] and shows you how to link your block to blocks on other pages.

[[Attachments/block-tutorial-fetching-data/fetching-data-person-grid.png]]

## Do Something When I Click It

It would be nice if it went to the person's details when their name is clicked, right?  You could always just write more code, but why would you when you've got Rock Blocks?  Let's just wire up our block so that it goes to the correct page when someone clicks on a particular row.

## Step 1 - add an event handler to the grid

Add a event named "gPeople_RowSelected" for the `OnRowSelected` property of the grid.  Also, let the grid know that the `Id` property represents the key/identifier for the item in each row by adding `DataKeyNames="Id"`.  We'll use the row's key value when we handle the OnRowSelected event in our code.

```aspx-cs
<Rock:Grid ID="gPeople" runat="server" AllowSorting="true" OnRowSelected="gPeople_RowSelected">
```

## Step 2 - handle that event in code

Now we can write the code to do something when a particular row is clicked.  Since Rock already has a page (and a named route) for viewing a person's details, all we need to do is get the person's Id (for the selected row) and redirect to the route.  Edit the *.cs file and add this event handler:

```csharp
    protected void gPeople_RowSelected( object sender, RowEventArgs e )
    {
        int personId = (int)e.RowKeyValues["Id"];
        Response.Redirect( string.Format( "~/Person/{0}", personId ), false );

        // this remaining stuff prevents .NET from quietly throwing ThreadAbortException
        Context.ApplicationInstance.CompleteRequest();
        return;
    }
```

That's all there is to it!

That was a bit too easy.  What will you do when there is no named route available?  Let's try another, more configurable approach you might need to use in those cases.


## Blocks Connect to Other Blocks

[[Attachments/block-tutorial-fetching-data/blocks-connect.png|align=right|float]] It's an extremely common situation to link your block to another page where a _somewhat related_ block lives.  If you add the `LinkedPage` attribute to your block, the administrator can wire up the page at run-time.

```csharp
    [LinkedPage( "Related Page", Order = 0 ) ]
```

[[Attachments/block-tutorial-fetching-data/block-properties-settings-linkedpage.png]]


All you need to do in your `gPeople_RowSelected` handler code is call the `NavigateToLinkedPage()` method while passing in the name of the query string parameter you want it to build along with the value for that parameter.

It would look something like this:

```csharp
    protected void gPeople_RowSelected( object sender, RowEventArgs e )
    {
        NavigateToLinkedPage( "RelatedPage", "PersonId", (int)e.RowKeyValues["Id"] );
    }
```

...and Rock will build a redirect link in the form of `.../page/[id-of-related-page]?PersonId=[id-of-selected-person]` (ex. http://mydomain.com/page/168?PersonId=3)

