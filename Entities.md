> TODO Write a brief explanation of entities or the Entity Framework.

# Code First

> TODO Explain how a 3rd party developer creates their own custom entities.

# Change Logging
If you would like the Rock framework to log or track changes made to your custom entities, you can use the "TrackChanges" decorator attribute on a model's properties as seen in this example:

```csharp
[Table( "crmPerson" )]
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
When the `Save()` method is called, the framework will automatically log any changes that were made to that property to the `coreEntityChange` table:

[[Attachments/Entities/change-logging.png|frame|alt="Sample records in the coreEntityChange table showing changes to a person type entity.]]

# Helper Methods

There are several useful classes/methods in the Rock project you may want to become familiar with.
## Rock.Reflection
* `FindTypes()` – Static method that will return a sorted dictionary object of all types that inherit from a specified base type. Will search through the Rock.dll and any other dll in the same folder (web/bin) that have a pattern of Rock.*.dll
* `ClassName()` – Static method that will return the [Description] attribute value of a given class type, or the class name if the attribute does not exist.
