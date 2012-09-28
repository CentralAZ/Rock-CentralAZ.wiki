Blocks are simply instances of BlockTypes.  Blocks are added to a page by adding them a zone on a _page_ or by adding them to a zone in a _layout_.  Adding a block to a zone in a _layout_ will cause all pages which use that layout to automatically include that block instance.

Here are several basic things to know about when developing your own custom block types:

* Instances of blocks can have admin/user controlled, configurable properties.  These can be used to change the behavior or default functionality of a BlockType. See Block Properties for details.
* The `AttributeValue(attributeName)` method can be used to get the value of any block property.
* Blocks can also use the `ThemePath` property as a prefix for any theme-specific resources (images, css, etc.).  To reference resources that are not part of a Theme use `ResolveUrl(path)`.
* Blocks can also control how long they are cached by using the `OutputCacheDuration` property.
* The cache methods (`AddCacheItem()`, `GetCacheItem()`, `FlushCacheItem()`) can be used to cache custom data across requests.  By default the item’s cache key will be unique to the block instance, but if caching more than one item in your block, you can specify a different key for each item.
* The `UserAuthorized(actionName)` method can be used to test whether the current user (if there is one) is allowed to perform the requested action
* If a block needs data from the page routing/path information (such as the action value or site ID) it can use the `PageParameter()` method to fetch the value. 
* The `CurrentPerson` property represents the currently authenticated (logged in) person and the `CurrentPersonId` is that person’s ID.

## BlockType Properties

When a BlockType class is decorated with one or more `Rock.Attribute.Property` attributes, instances of the BlockType will be able to store user (admin) provided values for those properties.  For example, a "Root Page" block property might be found on a BlockType whose purpose is to generate navigation in order store the value of the "root" page id.

```c#
    [Rock.Attribute.Property( 1, "Root Page", "The root page to use for
       the page collection. Defaults to the current page instance if not set.", false )]
```

[[Attachments/Blocks/s_BlockProperties.png|frame|alt=UI created by Rock to allow admins to set block properties]]

Based on the parameters given in the declaration, the property can be ordered, named, categorized, described, required, and a default value can be provided:

```c#
  Rock.Attribute.Property( int order, string name, string category, string description, bool required, string defaultValue )
```

>Note: Custom field types can be created (that exist in other assemblies) and utilized in block properties -- but that is an advanced topic to be covered elsewhere.

There is different kind of configurable property, called [[Global Attributes]], which are not block instance specific but instead are used to store configurable values for **any and all** blocks and code (Jobs, Transactions, etc.).  See the [[Global Attributes]] section for more information about these settings.


## Relative Paths


## Adding to document.head
## Sharing Objects Between Blocks
## Popup Windows
## Location
The standard location for all custom blocks is in the Plugins folder. Create your own folder under the Plugins folder to hold any custom blocks created by your team:

```
+---Plugins
    \---FakeCompany.com
        \---TimeClock
            \---Blocks
                    ExampleTimeBlock.ascx
                    ExampleTimeBlock.ascx.cs
```