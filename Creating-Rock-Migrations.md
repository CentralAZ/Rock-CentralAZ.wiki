There are some complexities with managing EF migrations in a multi-developer environment.  In fact, you really have to avoid having a situation where multiple developers have created overlapping (or parallel) migrations. We've found it's best to use the following high-level strategy for adding migrations to source control:

* Pull latest develop branch and make sure you've run the latest migrations
* If needed, merge your develop into your feature branch.
* Claim the [Migration Token](http://admin.sparkdevnetwork.org/page/19)
* Create a new migration for your branch and test, test, test (up and down).
* If needed, merge your feature branch to the develop branch.
* Push your develop branch to origin.

You should wait util your code is ready to commit to the develop branch before you build a migration.  Once your migration is pushed it's essentially going to include it into everyone else's development environment/database.  You better get it right ;)  ...but if you don't, see the section below on how to undo the trouble you might have created. 

Review and use the following checklists.

## Create the new migration class

1. Run any dev tools such as `Dev Tools\Sql\CodeGen_PagesBlocksAttributesMigration.sql` script.  It will output stuff you'll want to use in your next step.
2. Run `Add-Migration [YOUR_MIGRATION_NAME]`
3. Edit this skeleton migration and paste in the stuff from the MigrationUp output into your migration's `Up()` method and then the MigrationDown output into the `Down()` method.  Pay particular attention to the _order_ that things are deleted since you cannot delete many things unless any related items are first deleted.
4. **REVIEW** each item you just pasted.  Not all of them will be things you should include in _your_ migration.
5. Manually add any other data items that were not already accounted for by the SQL script including:
  * EntityTypes
  * NoteTypes
  * PageContext (if any of your blocks use Context you should double-check this one)
  * Global Attributes

### Verify Your Assumptions
**You MUST** double check your SQL looking for possible problems with your assumptions.  Use the following checklist to help you verify your SQL:

  1. Include GOOD comments.  Tell us what you're doing!
  2. Never use an ID always use a GUID.  If you need an ID go fetch it using a GUID.
  2. SELECT TOP(1) instead of assuming there is only one
  3. Explicitly add any needed attributes for your new block types.  DON'T rely on the system to add them for you.

**Important**: You should consider a few things when you're creating your `Up()` and `Down()` migration. For example, if your migration adds a new `NoteType` be aware that there could be `Note` records using it.  Those notes are things you did not create and it might be problematic if you destroyed that data. Similarly, if you could not delete it during a `Down()` then you probably should check if it exists already during the `Up()`.  Therefore you may want to do something like this in the `Up()`:

```csharp
    public override void Up()
    {
        Sql( @"
            -- Add 'Prayer Comment' NoteType if it's not already there
            DECLARE @PrayerCommentNoteTypeId int
            SELECT @PrayerCommentNoteTypeId = [Id] FROM [NoteType] WHERE [Guid] = '0EBABD75-0890-4756-A9EE-62626282BB5D'
            IF @PrayerCommentNoteTypeId IS NULL
            BEGIN
            INSERT INTO [NoteType] ...
                    ...
             ");
        // ...
    }
```

... and this in the `Down()`:

```csharp
    public override void Down()
    {
        Sql( @"
            -- Delete the NoteType but ONLY if it's not being used...
            IF NOT EXISTS(SELECT * FROM  [Note] WHERE [NoteTypeId] IN 
                (SELECT [Id] FROM [NoteType] WHERE [Guid] = '0EBABD75-0890-4756-A9EE-62626282BB5D' )
            )
            BEGIN
                DELETE [NoteType] WHERE [Guid] = '0EBABD75-0890-4756-A9EE-62626282BB5D'
            END
             ");

            // ...
    }
```

> Note: You can use the methods listed in the [Migration Helper Methods](Creating-Rock-Migrations#migrationhelpermethods) section below.

###Regarding quotes in migrations
Be sure to double-up any quotations that you make within a SQL command. For example, if you were tp want to have a string that said {He said "Rock"}, then you would write it as 'He said ""Rock""'. If working with JSON values within a SQL command, remember to only use double single-quotation marks, as the double double-quotation marks are used to distinguish between JSON keys and values.
## Test your new migration class

6. Replace your db name with a new database name into your RockContext connection string in your `web.connectionStrings.config` file.
7. Run Update-Database to see if it worked.
8. Verify everything by running Rock (F5) and checking every detail of your stuff.
9. If it's not good, return to step 3 in the previous section; otherwise proceed to next step.
10. Test your `Down()` migration by migrating back to the last migration that exists before your new migration.  Use the `Update-Database -TargetMigration:[THE_PREVIOUS_ONE]`.  If that was successful, continue.
11. If applicable, add some data using your new blocks (if any) and re-test your `Down()` and your `Up()` migrations.  This could shake out a few more assumptions you've made about your migration.
12. When everything is looking A-OK, proceed to the Commit/Push/Deploy section; otherwise go back to step 3 in the previous section.

> NOTE: Never delete your migration before you run a 'Down' migration (targetting the previous migration).


## Commit/Push/Deploy

If everything looks good, you can commit your changes, merge into the develop branch (as needed), and push up to origin develop branch.


## Trouble During Pull and Rebase

If you run into trouble during a git pull rebase it probably implies that someone else committed a migration before yours.  You should consider the following steps to undo/reorder your migration to come after the other new migrations.

   0. Determine if you should ignore (exclude from project) any new migrations that might be in your Rock.csproj file.  Resolve conflicts enough to be able to load the Rock project in Visual Studio.
   1. Perform an `Update-Database -TargetMigration:[THE_PREVIOUS_ONE]` to return to the migration prior to yours.
   2. Make a copy of you migration file (outside of your solution) and delete it.
   3. Re-include any migrations (if you excluded them in step 1) and run Update-Database.
   4. Recreate your migration using the procedure described in the earlier section.
   5. When everything's ready commit and push your changes to Github.

## Migration Helper Methods

### Attribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `DeleteAttribute` |  Deletes the attribute.  | string `guid`

### AttributeValue

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddAttributeValue` |  Adds a new attribute value for the given attributeGuid if it does not already exist.  | string `attributeGuid`, int `entityId`, string `value`, string `guid`

### Block

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddBlock` |  Adds the block.  | string `pageGuid`, string `layoutGuid`, string `blockTypeGuid`, string `name`, string `zone`, int `order`, string `guid`
  `AddBlock` |  Adds a new Block of the given block type to the given page (optional) and layout (optional), setting its values with the given parameter values. If only the layout is given, edit/configuration authorization will also be inserted into the Auth table for the admin role (GroupId 2).  | string `pageGuid`, string `layoutGuid`, string `blockTypeGuid`, string `name`, string `zone`, string `preHtml`, string `postHtml`, int `order`, string `guid`
  `DeleteBlock` |  Deletes the block and any authorization records that belonged to it.  | string `guid`

### BlockAttribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `DeleteBlockAttribute` |  Deletes the block Attribute.  | string `guid`

### BlockAttributeValue

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddBlockAttributeValue` |  Adds a new block attribute value for the given block guid and attribute guid, deleting any previously existing attribute value first.  | string `blockGuid`, string `attributeGuid`, string `value`
  `DeleteBlockAttributeValue` |  Deletes the block attribute value.  | string `blockGuid`, string `attributeGuid`

### BlockType

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddBlockType` |  Adds the type of the block.  | string `name`, string `description`, string `path`, string `guid`
  `UpdateBlockType` |  Updates the BlockType by path (if it exists); otherwise it inserts a new record. In either case it will be marked IsSystem.  | string `name`, string `description`, string `path`, string `category`, string `guid`
  `DeleteBlockType` |  Deletes the BlockType.  | string `guid`

### BlockTypeAttribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `UpdateBlockTypeAttribute` |  Updates the BlockType Attribute for the given blocktype and key (if it exists); otherwise it inserts a new record.  | string `blockTypeGuid`, string `fieldTypeGuid`, string `name`, string `key`, string `category`, string `description`, int `order`, string `defaultValue`, string `guid`

### DefinedType

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddDefinedType` |  Adds a new DefinedType.  | string `category`, string `name`, string `description`, string `guid`
  `DeleteDefinedType` |  Deletes the DefinedType.  | string `guid`

### DefinedValue

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddDefinedValue` |  Adds a new DefinedValue for the given DefinedType.  | string `definedTypeGuid`, string `name`, string `description`, string `guid`, bool `isSystem`
  `DeleteDefinedValue` |  Deletes the DefinedValue.  | string `guid`

### EntityAttribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddEntityAttribute` |  Adds a new EntityType Attribute for the given EntityType, FieldType, and name (key).  | string `entityTypeName`, string `fieldTypeGuid`, string `entityTypeQualifierColumn`, string `entityTypeQualifierValue`, string `name`, string `category`, string `description`, int `order`, string `defaultValue`, string `guid`

### EntityType

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `UpdateEntityType` |  Updates the EntityType by name (if it exists); otherwise it inserts a new record.  | string `name`, string `guid`, bool `isEntity`, bool `isSecured`
  `UpdateEntityType` |  Updates the EntityType by name (if it exists); otherwise it inserts a new record.  | string `name`, string `friendlyName`, string `assemblyName`, bool `isEntity`, bool `isSecured`, string `guid`
  `DeleteEntityType` |  Deletes the EntityType.  | string `guid`

### FieldType

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `UpdateFieldType` |  Updates the FieldType by assembly and className (if it exists); otherwise it inserts a new record.  | string `name`, string `description`, string `assembly`, string `className`, string `guid`, bool `IsSystem`
  `DeleteFieldType` |  Deletes the FieldType.  | string `guid`

### GlobalAttribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddGlobalAttribute` |  Adds a global Attribute for the given FieldType, entityTypeQualifierColumn, entityTypeQualifierValue and name (key). Note: This method delets the Attribute first if it had already existed.  | string `fieldTypeGuid`, string `entityTypeQualifierColumn`, string `entityTypeQualifierValue`, string `name`, string `description`, int `order`, string `defaultValue`, string `guid`

### GroupTypeGroupAttribute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddGroupTypeGroupAttribute` |  Adds a new GroupType "Group Attribute" for the given GroupType using the given values.  | string `groupTypeGuid`, string `fieldTypeGuid`, string `name`, string `description`, int `order`, string `defaultValue`, string `guid`

### Layout

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddLayout` |  Adds a new Layout to the given site.  | string `siteGuid`, string `fileName`, string `name`, string `description`, string `guid`
  `DeleteLayout` |  Deletes the Layout.  | string `guid`

### Page

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddPage` |  Adds a new Page to the given parent page. The new page will be ordered as last child of the parent page.  | string `parentPageGuid`, string `layoutGuid`, string `name`, string `description`, string `guid`, string `iconCssClass`
  `MovePage` |  Moves the Page to the new given parent page.  | string `pageGuid`, string `parentPageGuid`
  `DeletePage` |  Deletes the Page and any PageViews that use the page.  | string `guid`

### PageContext

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddPageContext` |  Adds a new PageContext to the given page.  | string `pageGuid`, string `entity`, string `idParameter`

### PageRoute

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddPageRoute` |  Adds a new PageRoute to the given page but only if the given route name does not exist.  | string `pageGuid`, string `route`

### SecurityAuth

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddSecurityAuth` |  Adds the security auth record for the given entity type and group.  | string `entityTypeName`, string `action`, string `groupGuid`, string `authGuid`
  `DeleteSecurityAuth` |  Deletes the security auth record.  | string `guid`

### SecurityAuthForPage

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddSecurityAuthForPage` |  Adds the page security authentication. Set GroupGuid to null when setting to a special role  | string `pageGuid`, string `action`, string `groupGuid`, Rock.Model.SpecialRole `specialRole`, string `authGuid`

### SecurityRoleGroup

  Method         | Description                            | Signature
  -------------- | -------------------------------------- | -------------------
  `AddSecurityRoleGroup` |  Adds the security role group.  | string `name`, string `description`, string `guid`
  `DeleteSecurityRoleGroup` |  Deletes the security role group.  | string `guid`