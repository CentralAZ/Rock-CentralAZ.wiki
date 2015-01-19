**********************************************
**NOTICE**!

THIS DOCUMENT IS SCHEDULED FOR DELETION. 

You can find this material in the [101 Launchpad book](http://www.rockrms.com/Rock/Book/16/16).
**********************************************

Rock provides several extension methods to various .NET objects. For a developer to take advantage of these, they just need to add a using to the base `Rock` namespace.

```csharp

    using Rock;
```

Here are a few methods we thought we'd highlight for you (-- just enough to give you some incentive to go read the code.)

## Boolean Methods

* `ToYesNo()` - Returns Yes for `true` and No for `false`.


## Enum

* `ConvertToString()` - Converts to the enum value to it's string value.  We even split on the case changes such that an enum of RecordStatus would return "Record Status".

* `ConvertToInt()` - Vice versa -- for consistency.

* `ConvertToEnum()` - Converts a string value to an enum value.  This one is worth showing...

```csharp
    // Assuming you've got an enum such as:
    public enum Status
    {
        Success,
        Fail,
        EpicFail,
    }

    // elsewhere, you can get the proper enum if you've only got the string value:
    Status s = "Epic Fail".ConvertToEnum<Status>();    // w00t!
```


## DropDownList/ListControl Extensions

* `BindToDefinedType( DefinedTypeCache )` - Binds a given DefinedType to your drop down ListControl.  Example:

```csharp
    ListControl ddl = new ListControl();
    ddl.BindToDefinedType( DefinedTypeCache.Read( myConfiguredDefinedTypeGuid ) );
```


## HtmlControl and WebControl Extension Methods

* `AddCssClass(string)` - Adds the specified class to the Html control.

Example

```csharp
    var linkButton = e.Item.FindControl( "lbSelect" ) as LinkButton;
    linkButton.AddCssClass( "btn-dimmed" );
```

* `RemoveCssClass(string)` - Removes the specified class to the Html control.


## String Extension Methods

* `FormatAsHtmlTitle()` - Adds special markup to allow well designed titles. Specifically wraps the first word of the string with `<span class='first-word'></span>`.

* `Ellipsis(int)` - Truncates a string after a max length and adds ellipsis.  Truncation will occur at first space prior to maxLength.

* `EscapeQuotes()` - turns `'` into `\\'` and turns `"` into `\\"`

* `Pluralize()` - Pluralizes the specified string. In other words book becomes books and candy becomes candies.

* `Singularize()` - Does the opposite of `Pluralize`.

* `SplitCase()` - Splits "camelCase" or "PascalCase" strings into "camel Case" and "Pascal Case". 
 
* `SplitDelimitedValues(bool)` - Returns a string array after splitting on any combination of whitespace, comma, semi-colon, or pipe characters.  Use the 
