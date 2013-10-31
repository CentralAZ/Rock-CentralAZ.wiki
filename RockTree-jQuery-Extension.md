RockTree is a jQuery TreeView plugin written specifically for RockChMS. We couldn't find a good TreeView solution that supported multi-select, that looked good, and that implemented Bootstrap 3, so we wrote our own.

### Basic Usage

```javascript
$('#some-element').rockTree();
```

### Options

| Setting Name | Data Type | Description |
|--------------|-----------|-------------|
| **id**       | `string`  | Represents the numeric Id or Guid of a node. This option will be used in combination with the `restUrl` option to pre-fetch data. |

* **id**: `string` Represents the numeric Id or Guid of a node. This option will be used in combination with the `restUrl` option to pre-fetch data.
* **selectedIds**: `array` Represents the set of Ids or Guids that should be pre-selected after the tree's data is loaded.
* **expandedIds**: `array` Represents the set of Ids or Guids of tree nodes that should be pre-fetched and expanded after the tree's data is loaded.
* **restUrl**: `string` The REST endpoint that the tree will use to fetch data from.
* **local**: `array` Represents a hierarchical data structure that RockTree will attempt to map into its internal data set.
* **multiselect**: `bool` Determines whether or not more than one tree node can be selected at a time.
* **loadingHtml**: `string` Represents the HTML that will be rendered when a node's content is being loaded remotely.
* **iconClasses**:

### Local or Remote data

### Events