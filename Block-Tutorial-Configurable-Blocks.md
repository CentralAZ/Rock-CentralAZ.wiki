This tutorial continues from from the [[second tutorial|Block-Tutorial-Fetching-Data]] and shows you how to make a block configurable using [[Block Attributes|Blocks#block-field-attributes]].

## Reviewing Your Options

Now we have a grid with potentially millions of records.  That's great but what if we want that list to only show male gender people?  Well, you could hard code that logic into a `Where` clause like this:

```csharp
   var items = new PersonService().Queryable().Where( p => p.Gender == Gender.Male ).ToList();
```

But it might make more sense to make the gender a _configurable_ setting for this block.  This is where Block Attributes come in handy.  Block Attributes are one of Rock's amazingly powerful features.

## Step 1 - add an attribute

Edit the `HelloWorldFetchingData.ascx.cs` file and add a `CustomRadioListField` attribute just above the class definition like this:

```csharp

    using Rock.Attribute;

    // ...

    [CustomRadioListField( "Gender Filter", "select to only show records for that gender",
         "1:Male,2:Female", required: false )]
    public partial class HelloWorldFetchingData : RockBlock
    {
```

> NOTE: The `using Rock.Attribute;` gives you access to all the different block field attributes in Rock.

Adding that line optionally allows the administrator who puts the block on a page to pick either `Male` or `Female` in the block property settings.  It's optional because we set the `required` parameter to `false`.  Clicking the "Block Configuration" icon ([[Attachments/Adding-Pages-and-Blocks/block-configuration-icon.png]]) in the Admin Toolbar will now show you an additional setting for your block:

[[Attachments/block-tutorial-fetching-data/block-properties-settings.png]]


Now all we need to do is get and use that value in our code...


## Step 2 - get and use the attribute value

Now let's fetch the optional gender value using Rock's `GetAttributeValue()` method passing it our attribute's key, `GenderFilter`, which is the attribute name with any spaces removed. 

```csharp
    protected void Page_Load( object sender, EventArgs e )
    {
        var genderValue = GetAttributeValue( "GenderFilter" );
```

Now we can use that value (if it's set) to limit who is selected in our query.  Let's change our variables so that we can optionally perform the `Where()` clause and later call the `ToList()` method when we set the grid's data-source.

We'll also use the handy `ConvertToEnum()` extension method to convert our `1` and `2` into a proper Gender enumeration. 

```csharp
        var query = new PersonService().Queryable();

        if ( ! string.IsNullOrEmpty( genderValue ) )
        {
            Gender gender = genderValue.ConvertToEnum<Gender>();
            query = query.Where( p => p.Gender == gender );
        }

        gPeople.DataSource = query.ToList();
        gPeople.DataBind();
```

> NOTE: The `using Rock;` gives you access to all of Rock's useful extension methods.


## Final Code

When finished your entire *.cs file should look something like this:

```csharp
using System;
using System.Linq;

using Rock;
using Rock.Attribute;
using Rock.Model;
using Rock.Web.UI;

namespace com.CodersForChrist.Tutorials
{
    [CustomRadioListField( "Gender Filter", "select to only show records for that gender",
         "1:Male,2:Female", required: false )]
    public partial class HelloWorldFetchingData : RockBlock
    {
        protected void Page_Load( object sender, EventArgs e )
        {
            var genderValue = GetAttributeValue( "GenderFilter" );
            var query = new PersonService().Queryable();

            if ( ! string.IsNullOrEmpty( genderValue ) )
            {
                Gender gender = genderValue.ConvertToEnum<Gender>();
                query = query.Where( p => p.Gender == gender );
            }

            gPeople.DataSource = query.ToList();
            gPeople.DataBind();
        }
    }
}
```

Now depending on how you set the block property attribute you'll see different results.

When the block is set to Male...

[[Attachments/block-tutorial-fetching-data/fetching-data-person-grid-males.png]]

When the block is set to Female...

[[Attachments/block-tutorial-fetching-data/fetching-data-person-grid-females.png]]
