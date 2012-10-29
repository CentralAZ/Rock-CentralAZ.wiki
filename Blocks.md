As mentioned in the [[Basic Rock Concepts]] section, BlockTypes are simply ASP.NET User Controls that inherit from `Rock.Web.UI.RockBlock`.

Blocks are simply instances of BlockTypes.  Blocks are added to a page by adding them a zone on a _page_ or by adding them to a
zone in a _layout_.  Adding a block to a zone in a _layout_ will cause all pages which use that layout to automatically include that block instance.

# Developing Custom Blocks

Here are several basic things to know about when developing your own custom block types:

* Instances of blocks can have admin/user controlled, configurable properties.  These can be used to change the behavior or default
functionality of a BlockType. See Block Properties for details.
* Blocks can also use the `ThemePath` property as a prefix for any theme-specific resources (images, css, etc.).  To reference
resources that are not part of a Theme use `ResolveUrl(path)`.
* Blocks can also control how long they are cached by using the `OutputCacheDuration` property.
* The cache methods (`AddCacheItem()`, `GetCacheItem()`, `FlushCacheItem()`) can be used to cache custom
data across requests.  By default the item’s cache key will be unique to the block instance, but if caching more
than one item in your block, you can specify a different key for each item.
* The `IsUserAuthorized(string action)` method should be used to secure access to certain functionality.
* If a block needs data from the page routing/path information (such as the action value or site ID) it can use
the `PageParameter()` method to fetch the value. 
* The `CurrentPerson` property represents the currently authenticated (logged in) person and
the `CurrentPersonId` is that person’s ID.
* The `CurrentPage` property represents the page the block is currently on.

## Block Properties

When a BlockType class is decorated with one or more `Rock.Web.UI.BlockProperty` attributes, instances of the BlockType
will be able to store user (admin) provided values for those properties.  For example, a "Root Page" block property might
be found on a BlockType whose purpose is to generate navigation in order store the value of the "root" page id.

```c#
    using Rock.Web.UI;

    [BlockProperty( 1, "Root Page", "The root page to use for
       the page collection. Defaults to the current page instance if not set.", false )]
```

[[Attachments/Blocks/s_BlockProperties.png|frame|alt=UI created by Rock to allow admins to set block properties]]

Based on the parameters given in the declaration, the property can be ordered, named, categorized, described, required,
and a default value can be provided:

```c#
  BlockProperty( int order, string name, string category, string description, bool required, string defaultValue )
```

To retrieve the stored property value use the `AttributeValue(attributeName)` method.

```c#
    int pageId = Convert.ToInt32( AttributeValue( "RootPage") );
```


>Note: Custom field types can be created (that exist in other assemblies) and utilized in block properties -- but that is an advanced topic to be covered elsewhere.

There is different kind of configurable property, called [[Global Attributes]], which are not block instance specific but instead
are used to store configurable values for **any and all** blocks and code ([[Scheduled Jobs]], [[Transactions]], etc.).  See the [[Global Attributes]] section for more information about these settings.

## Securing Access

Securing functionality access within your block is easy to do.  To test whether the current user (if there is one)
is allowed to perform the requested action just use the `IsUserAuthorized (string action)` method
where action is one of "View", "Edit", or "Configure" as seen here:

```c#

    if ( ! IsUserAuthorized( "View" ) )
    {
        message = "You are not allowed to see this content.";
        ...

    if ( IsUserAuthorized( "Edit" ) || IsUserAuthorized( "Configure" ) )
    {
        rGrid.Actions.IsAddEnabled = true;
        ...
```

If you need to define additional custom action names to control your custom functionality, you can simply decorate
your block with `[AdditionalActions()]` like this:

```c#
    [AdditionalActions( new string[] { "Approve" } )]
```

Once you do this, you can then use the `IsUserAuthorized(string action)` method to verify user authorization.

## Relative Paths
Both the BlockType and the [[Page]] entities have a public `ThemePath` property that can be used in either a block
or template file to get the resolved path to the current theme folder. Here’s an example of how to use this property:

Markup
```aspx-cs
    <img src="<%= ThemePath %>/Images/avatar.gif">
```

Code Behind
```c#
    myImg.ImageUrl = ThemePath + "/Images/avatar.gif";
```

If trying to reference a resource that is not in the theme folder, you can use the `ResolveUrl()` method of
the `System.Web.UI.Control` object. For example:

```aspx-cs
    <link type="text/css" rel="stylesheet" href='<%# ResolveUrl("~/CSS/reset-core.css") %>' />
```

## Adding to document.head

When a block needs to add a reference into the page Head for another asset (JavaScript, CSS, etc.) it should use one
of these methods from the `Page` class.  The path should be relative to the layout template.

JavaScript - ```CurrentPage.AddScriptLink( this.Page, "../../../scripts/ckeditor/ckeditor.js" );```
CSS - ```CurrentPage.AddCSSLink( this.Page, "../..//css/cms-core.css" );```
Custom – ```PageInstance.AddHtmlLink( this.Page, linkObject );```

Example Usage:
```c#
    System.Web.UI.HtmlControls.HtmlLink rssLink = new System.Web.UI.HtmlControls.HtmlLink();
    rssLink.Attributes.Add( ”type”, ”application/rss+xml”);
    rssLink.Attributes.Add( ”rel”, ”alternate” );
    rssLink.Attributes.Add( ”href”, blog.PublicFeedAddress );
    rssLink.Attributes.Add( ”title”, ”RSS” );
    PageInstance.AddHtmlLink( this.Page, rssLink );
```

## Sharing Objects Between Blocks
Blocks can communicate with each other through the sharing of objects.  The base `Block` class has a CurrentPage object
that is a reference to the current Cms `Page` object. This object has two methods for saving and retrieving shared
objects specific to current page request. Within your block, you can call:

```c#
   CurrentPage.SaveSharedItem( string key, object item )`
   CurrentPage.GetSharedItem( string key )
```

Example Usage:

```c#
// try loading the blog object from the page cache
Rock.Models.Cms.Blog blog = CurrentPage.GetSharedItem( "blog" ) as Rock.Models.Cms.Blog;
 
if ( blog == null )
{
	blog = blogService.GetBlog( blogId );
	CurrentPage.SaveSharedItem( "blog", blog );
}
```

>It’s worth noting that the order in which loaded blocks modify these shared objects cannot be guaranteed without further preparation and coordination.


## Popup Windows
In Rock ChMS we've abstracted the jQuery plugin used for displaying popup windows to standardize its look (animation settings, size, etc) by creating our own "popup" jQuery plugin. It's located in RockWeb\Scripts\rock\popup.js. It currently implements the colorbox plugin but if we later decide to switch from colorbox to something new, it will be an easy swap (provided all Rock Blocks are using our popup plugin).
To implement a popup, you'll first need to create an anchor tag where the href attribute is either the id of a div element on the same page, or an external page's url. When using the id of a div, it's important to include the '#' character. The plugin evaluates the first character of the href property and will set things up differently (inline div vs. external page) based on the presence of this character.
You can call the plugin for your anchors like so:

```javascript
    $(document).ready(function () {
        $('a.zone-blocks').popup();
    });
```

This is all that is needed to display a popup with the default values. Any of the default values can be overridden though. Here's an example overriding the width and `onClosed`:

```javascript
    $('a.zone-blocks').popup({height: '80%', onClosed:function(){ location.reload(true); }});
```

> Note: When using an inline div, your div should be wrapped within another div that has the display:none css style.

## Location
The standard location for all custom blocks is in the Plugins folder. Create your own folder under the Plugins
folder to hold any custom blocks created by your team:

```
+---Plugins
    \---FakeCompany.com
        \---TimeClock
            \---Blocks
                    ExampleTimeBlock.ascx
                    ExampleTimeBlock.ascx.cs
```

# Performance Considerations

## Page_Init vs. OnInit

There's not really any big difference besides preference. Overriding the base method (`OnInit`) may be slightly
faster than invoking an event delegate (`Page_Init`), and it also doesn't require using the `AutoEventWireup`
feature, but essentially it comes down to preference. My preference is to override the event. (I.e. use `OnInit` or
`OnLoad` instead of `Page_Init` or `Page_Load`).
[This article](http://weblogs.asp.net/infinitiesloop/archive/2008/03/24/onload-vs-page-load-vs-load-event.aspx)
discusses this in detail.

## OnInit vs. OnLoad

There's a significant difference between putting code into the `OnInit` (`Page_Init`) method compared to the
`OnLoad` (`Page_Load`) method, specifically in how it affects `ViewState`. Any change you make to a control
in the Init portion of the page life cycle does not need to be added to `ViewState`, however, if changed in the
Load portion it does. Consider a dropdown box of all the states. If you load the dropdown in the `OnLoad `method,
all of the 50 items of the dropdown box will be added to the `ViewState` collection, but if you load it in the `OnInit`
method, they will not. For performance sake, we want to keep `ViewState` as small as possible. So whenever
possible **set the properties of controls in the `OnInit` method**.
Please read [this article on Understanding ViewState](http://weblogs.asp.net/infinitiesloop/archive/2006/08/03/Truly-Understanding-Viewstate.aspx).

## Caching

To cache methods (`AddCacheItem()`, `GetCacheItem()`, `FlushCacheItem()`) can be used to cache custom data across requests. By default the item's cache key will be unique to the block but if caching several items in your block you can specify your own custom keys for each item.

```c#
    // Store into cache
    int cacheDuration = 0;
    if ( Int32.TryParse( AttributeValue( "CacheDuration" ), out cacheDuration ) && cacheDuration > 0 )
    {
        AddCacheItem( entityValue, html, cacheDuration );
    ...

    // Elsewhere, pull from cache
    string entityValue = EntityValue();
    string cachedContent = GetCacheItem( entityValue ) as string;


    // When finished, flush the cache
    FlushCacheItem( entityValue );
```
