Blocks are instances of BlockTypes.  Blocks are added to a page by adding them a zone on a _page_ or by adding them to a zone in a _layout_.  Adding a block to a zone in a layout will cause all pages which use that layout to automatically have an instance of that block.

Blocks 
Here are several basic things to know about when developing your own custom block types:

* Instances of blocks can have admin/user controlled, configurable properties.  These can be used to change the behavior or default functionality of a BlockType. See Block Properties for details.
* The `AttributeValue(attributeName)` method can be used to get the value of any block property.
* Blocks can also use the `ThemePath` property as a prefix for any theme-specific resources (images, css, etc.).  To reference resources that are not part of a Theme use `ResolveUrl(path)`.
* Blocks can also control how long they are cached by using the `OutputCacheDuration` property.
* The cache methods (`AddCacheItem()`, `GetCacheItem()`, `FlushCacheItem()`) can be used to cache custom data across requests.  By default the item’s cache key will be unique to the block instance, but if caching more than one item in your block, you can specify a different key for each item.
* The `UserAuthorized(actionName)` method can be used to test whether the current user (if there is one) is allowed to perform the requested action
* If a block needs data from the page routing/path information (such as the action value or site ID) it can use the `PageParameter()` method to fetch the value. 
* The `CurrentPerson` property represents the currently authenticated (logged in) person and the `CurrentPersonId` is that person’s ID.

## Block Properties
## Relative Paths
## Adding to document.head
## Sharing Objects Between Blocks
## Popup Windows