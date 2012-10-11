Sometime it's advantageous to create a block that can perform some generic functionality against a variety of other entities.  Adding the `[ContextAware]` decoration to your block will give it the ability use the entity that is in the "Context".

The attribute can be used in one of two ways. If your block can support context for any type of entity, you’d just decorate it with the [ContextAware] attribute without any parameter such as:

```c#
namespace RockWeb.Blocks.Core
{
    /// <summary>
    /// User control for editing the value(s) of a set of attributes for a given entity and category
    /// </summary>
    [ContextAware]
    [Rock.Attribute.Property( 1, "Entity Qualifier Column", "Filter", "The entity column to evaluate when determining if this attribute applies to the entity", false, "" )]
    [Rock.Attribute.Property( 2, "Entity Qualifier Value", "Filter", "The entity column value to evaluate.  Attributes will only apply to entities with this value", false, "" )]
    [Rock.Attribute.Property( 3, "Attribute Categories", "Filter", "Delimited List of Attribute Category Names", true, "" )]
    [Rock.Attribute.Property( 4, "Xslt File", "Behavior", "XSLT File to use.", false, "AttributeValues.xslt" )]
	public partial class AttributeCategoryView : RockBlock
```

Then, when you _add your block to a page_, the framework will automatically add a block property for the user-admin to set the type of entity that is providing context.

[[Attachments/Context-Aware-Blocks/Block-properties-config-context.png]]

If your block only supports a specific entity type, you can include that type in the `[ContextAware]` attribute like this:

```c#
namespace Rock.Web.UI
{
    /// <summary>
    /// A Block used on the person detail page
    /// </summary>
    [ContextAware( "Rock.Crm.Person" )]
    public class PersonBlock : RockBlock
```

> In this case, user-admin configuration is unnecessary since the block only supports a single entity type.

## Using the Context
The page and framework are responsible for putting the necessary entities into the context when appropriate.

To continue with the previous example of a block that is context aware of a `Rock.Crm.Person` entity, in order to obtain the actual person in the context, the block would find it in the `ContextEntities` dictionary via the key (which in this case is "Rock.Crm.Person") as demonstrated here:

```c#
if ( ContextEntities.ContainsKey( "Rock.Crm.Person" ) )
{
    Person = ContextEntities["Rock.Crm.Person"] as Person;
```
