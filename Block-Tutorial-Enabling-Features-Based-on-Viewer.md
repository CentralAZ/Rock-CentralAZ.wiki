This continues from the [[fourth tutorial|block-tutorial-connecting-blocks]] to show you how use authorization checking to control access to your block's features.

## Let Editors Edit

It would be nice if [[our block|block-tutorial-connecting-blocks]] exposed an "Add" button on the grid, but only when the person viewing it is "authorized".  This is easy to do using one of Rock's [[built in authorization checks|Blocks#securing-access]].

## Step 1 - check the user's authorization

Use the `IsUserAuthorized()` method by passing it the name of an action.  If it returns true, we can set the grid's Action bar to show the "add" button.

```csharp
        protected void Page_Load( object sender, EventArgs e )
        {
            if ( IsUserAuthorized( "Edit" ) )
            {
                gPeople.Actions.ShowAdd = true;
            }

            // ...
```

`IsUserAuthorized` automatically uses the person who's currently logged in (a.k.a. `CurrentPerson`) and checks the internal permissions for the person, their roles, and the **current block instance**.  This means different _instances_ of your block can each have their own security/permission settings.

> NOTE: Now what if it makes more sense for your block's authorization checks to always be based on _the page_ where it lives?  You could use a the page authorization check method like this `CurrentPage.IsAuthorized( "Edit" , CurrentPerson )`.

Assuming you've got the correct permssions, the end result is a grid with the standard Add button on the bottom.

![](Attachments/block-tutorial-fetching-data/grid-with-add-button.png)

# Wrap Up

Although we're finished showing you the basics of checking authorization, let's wrap this up by showing you how to handle the click action for your new Add button.  We'll add the click handler into .Net's `OnInit()` method.

Let's also clean up our code and move the authorization checks into the `OnInit()` method like this:

```csharp
        protected override void OnInit( EventArgs e )
        {
            base.OnInit( e );

            if ( IsUserAuthorized( "Edit" ) )
            {
                gPeople.Actions.ShowAdd = true;
                gPeople.Actions.AddClick += gPeople_Add;
            }
        }

        protected void gPeople_Add( object sender, EventArgs e )
        {
            Response.Redirect( "~/NewFamily/" );
        }
```

> NOTE: For details about using [["Page_Load (OnLoad) vs OnInit" read the Performance Considerations|Blocks#oninit-vs-onload]] in the Blocks documentation.

Once again, we can rely on a built-in, named route which handles adding new people/families.

Lastly, for best practice sake, we'll move our grid data binding code into it's own method and then only call it when the page is not undergoing a post-back.

Here is the final, complete code:

```csharp
using System;
using System.Linq;

using Rock;
using Rock.Attribute;
using Rock.Model;
using Rock.Web.UI;

namespace com.CodersForChrist.Tutorials
{
    [LinkedPage( "Related Page", Order = 0 )]
    [CustomRadioListField( "Gender Filter", "select to only show records for that gender",
        "1:Male,2:Female", required: false )]
    public partial class HelloWorldFetchingData : RockBlock
    {
        protected override void OnInit( EventArgs e )
        {
            base.OnInit( e );

            if ( IsUserAuthorized( "Edit" ) )
            {
                gPeople.Actions.ShowAdd = true;
                gPeople.Actions.AddClick += gPeople_Add;
            }
        }

        protected void Page_Load( object sender, EventArgs e )
        {
            if ( !IsPostBack )
            {
                BindGrid();
            }
        }

        private void BindGrid()
        {
            var genderValue = GetAttributeValue( "GenderFilter" );
            var query = new PersonService().Queryable();

            if ( !string.IsNullOrEmpty( genderValue ) )
            {
                Gender gender = genderValue.ConvertToEnum<Gender>();
                query = query.Where( p => p.Gender == gender );
            }

            gPeople.DataSource = query.ToList();
            gPeople.DataBind();
        }

        protected void gPeople_Add( object sender, EventArgs e )
        {
            Response.Redirect( "~/NewFamily/" );
        }

        protected void gPeople_RowSelected( object sender, Rock.Web.UI.Controls.RowEventArgs e )
        {
            NavigateToLinkedPage( "RelatedPage", "PersonId", (int)e.RowKeyValues["Id"] );
        }
    }
}
```