This tutorial continues the [[fourth tutorial|block-tutorial-connecting-blocks]] and shows you how to do some security/permission checking in order to control access to features of your block.

## Let Editors Edit

It would be nice if [[our block|block-tutorial-connecting-blocks]] exposed an "Add New" button on the grid when the person viewing it is authorized to edit.  Using one of Rock's [[built in authorization checks|Blocks#securing-access]] makes this easy.

## Step 1 - check their authorization

Use the `IsUserAuthorized()` method passing it the name of an action.  If it returns true, we can set the grid's Action bar to show the "add" button.

```csharp
    if ( IsUserAuthorized( "Edit" ) )
    {
        gPeople.Actions.ShowAdd = true;
    }
```

`IsUserAuthorized` automatically uses the person who's currently logged in (a.k.a. `CurrentPerson`) and checks the internal permissions for the person, their roles, and the **current block instance**.  This means different _instances_ of your block can each have their own security/permission settings.

> NOTE: Now what if it makes more sense for your block's authorization checks to always be based on _the page_ where it lives?  You could use a the page authorization check method like this `CurrentPage.IsAuthorized( "Edit" , CurrentPerson )`.

Assuming you've got the correct permssions, the end result is a grid with the standard Add button on the bottom.

![](Attachments/block-tutorial-fetching-data/grid-with-add-button.png)
