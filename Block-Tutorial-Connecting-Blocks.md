This tutorial continues from the [[third tutorial|Block-Tutorial-Configurable-Blocks]] and shows you how to link your block to blocks on other pages.

[[Attachments/block-tutorial-fetching-data/fetching-data-person-grid.png]]

## Do Something When I Click a Row

It would be nice if [[our block|Block-Tutorial-Configurable-Blocks]] took you to the person's details when their name was clicked, right?  This is quite easy to do.  Let's just wire up our block so that it goes to the correct page when someone clicks on a particular row.

## Step 1 - add an event handler to the grid

Add a event named "gPeople_RowSelected" for the `OnRowSelected` property of the grid.  We also need to let the grid know that the `Id` property represents the key/identifier for the item in each row.  We do this by adding `DataKeyNames="Id"` to the grid's markup.  We will use the row's key value when we handle the OnRowSelected event in our code.

```aspx-cs
<Rock:Grid ID="gPeople" runat="server" AllowSorting="true"
   OnRowSelected="gPeople_RowSelected" DataKeyNames="Id">
```

## Step 2 - handle that event in code

Now we can write the code to do something when a particular row is clicked.  Since Rock already has a page (and a named route) for viewing a person's details, all we need to do is grab the person's Id (for the selected row) and redirect to the route (which is "~/Person/{0}").  Edit the *.cs file and add this event handler:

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

That was a bit too easy.  What will you do when there is no _named route_ available?  Let's try a different, configuration based approach that you might need to use in those cases.


## Blocks Connect to Other Blocks

[[Attachments/block-tutorial-fetching-data/blocks-connect.png|align=right|float]] It's a common situation to link your block to another page where a _somewhat related_ block lives.  If you add the `LinkedPage` attribute to your block, the administrator can wire up the page at run-time.

```csharp
    [LinkedPage( "Related Page", Order = 0 ) ]
```

[[Attachments/block-tutorial-fetching-data/block-properties-settings-linkedpage.png]]


All you need to do in your `gPeople_RowSelected` handler code is call the `NavigateToLinkedPage()` method and pass in the _name_ of the query string parameter and the _value_ for that parameter.

It would look something like this:

```csharp
    protected void gPeople_RowSelected( object sender, RowEventArgs e )
    {
        NavigateToLinkedPage( "RelatedPage", "PersonId", (int)e.RowKeyValues["Id"] );
    }
```

...and Rock will build a redirect link in the form of `.../page/[id-of-related-page]?PersonId=[id-of-selected-person]` (ex. http://mydomain.com/page/168?PersonId=3)
