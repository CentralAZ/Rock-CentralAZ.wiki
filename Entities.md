> TODO Write a brief explanation of entities or the Entity Framework.

All Rock models should extend `Model` unless they don't require security and attributes (which would be rare). In that case, they extend `Entity`.

# Code First

> TODO Explain how a 3rd party developer creates their own custom entities.

# Change Logging
If you would like the Rock framework to log or track changes made to your custom entities, you can use the `[TrackChanges]` decorator attribute on a model's properties as seen in this example:

```csharp
[Table( "Person" )]
public partial class Person : Model<Person>
{
	// ...
	
	/// <summary>
	/// Gets or sets the Nick Name.
	/// </summary>
	/// <value>
	/// Nick Name.
	/// </value>
	[MaxLength( 50 )]
	[TrackChanges]
	[DataMember]
	public string NickName { get; set; }
	// ...
```
When the `Save()` method is called, the framework will automatically log any changes that were made to that property to the `EntityChange` table:

[[Attachments/Entities/change-logging.png|frame|alt=Sample records in the EntityChange table showing changes to a person type entity.]]

# Audit Logging

All changes to entities will now be saved to the `Audit` table.  The `[NotAudited]` attribute can be added to a class or property to prevent changes to that class or property from being logged to the audit table.  (Currently the `ExceptionLog`, `EntityChange`, and `Audit` entities are the only models not logging changes. Any changes to the `LastActivityDate` property on the `UserLogin` table are not logged but the `LastLoginDate` is logged.) When a property on an entity has the `[NotAudited]` attribute changes to that entity will only get logged if _at least one_ of the _other_ properties (without the attribute) are modified.

The `Audit` table includes the entity type, it's name (title), the properties changed and the type of update (Add, Modify, Delete), the date and ID of the person making the change.

# Helper Methods

There are several useful classes/methods in the Rock project you may want to become familiar with.
## Rock.Reflection
* `FindTypes()` – Static method that will return a sorted dictionary object of all types that inherit from a specified base type. Will search through the Rock.dll and any other dll in the same folder (web/bin) that have a pattern of Rock.*.dll
* `ClassName()` – Static method that will return the [Description] attribute value of a given class type, or the class name if the attribute does not exist.