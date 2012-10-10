This project contains the entity framework (EF) models, repository, services, migrations, etc. -- or nearly everything that is not a test, part of the REST api, or the website.

[[Attachments/Rock-(Framework)-Project/Rock.csproj.png]]

**Models** - Each class is put under a logical folder whose name comes from the database table prefix (ie, the Location entity from the table `crmLocation` goes into the Crm folder) and represents an EF entity whose data is persisted using a corresponding repository class described next.

>The `Model` class extends the `Entity` base class and implements security and attributes.  Most core and custom entities will inherit from the `Model` class, however some classes will inherit directly from `Entity` (such as `Attribute`, `AtrributeQualifier`, `AtrributeValue`, `Service`, etc.).  

[[Attachments/Rock-(Framework)-Project/model-layers.png]]


**Service Classes** - These classes (such as `LocationService.cs`) inherit from the `Service` class and represent the proper way to interact (retrieve/save) with the corresponding entities which are persisted in the repository.

```csharp
var locationService = new LocationService();
var locationService = new LocationService();
var location = locationService.GetByStreet1AndStreet2AndCityAndStateAndZip( "555 Main", "", "Chicago", "IL", "60001" );
location.Street1 = "555 Main St";
locationService.Save();
```

Corresponding partial classes (such as `LocationService.partial.cs`) would hold the non-auto generated "business logic" and convenience methods for the entity.

**Dto Classes** - These Data Transfer Objects (such as `LocationDto.cs`) represent the light-weight, disconnected (from the repository) objects that are suitable for transmission across the wire.  They implement the `IDto` interface.

##Cms Entities

The Cms entities are the parts that make up the Content Management System of Rock. These are primarily Sites, Pages, and Blocks. Other notable entities are Auth and User.

**Sites** – These typically correspond to a unique website or domain and are comprised of a collection of pages.

**Page** – A page belongs to a site and also has a layout which defines its structure or zones (header, footer, main, etc.). A page can have a parent page and can also have one or more child pages.

**Blocks** – These "building blocks" represent reusable pieces of functionality (ASP.NET UserControls). Blocks can be added to a page by adding them a zone on a page or by adding them to a zone in a layout. See Blocks for more details.

**Auth** – Are used to manage authorization (who can do what) of various Rock entities.

**User** – This represents the authenticated user viewing the website (or Rock application). It typically goes hand-in-hand with the Auth class.