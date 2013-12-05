Blocks and Pages have a feature which facilitates easily reading and saving a users preferences (person settings/attributes). The base `Page` and `Block` classes have a `GetUserPreference(string key)` and a `SetUserPreference(string key, string value)` method that you can use in your blocks to save the _currently logged in user's_ preferences.

# SetUserPreference

A user's preferences can be stored for later use. In this example you can see the [Rock:Grid](https://github.com/SparkDevNetwork/Rock-ChMS/wiki/UI-Toolkit#Rock:Grid) saving a collection of the current block's filter preferences previously stored for the current user:

```c#
	int usersPageSize;
	
	// ...
	
	SetUserPreference( "grid-page-size-preference", usersPageSize.ToString() );
```

# GetUserPreference

A user's individual preference setting can be retrieved for use in your code using the `GetUserPreferences( string )` method.  Here we see the current user's preferred page size setting fetched:

```c#
	// grid-page-size-preference is a 'global' setting (not specific to one single block)
	string usersPageSize = GetUserPreference( "grid-page-size-preference" );
```

In another pseudo example, we see the [Rock:Grid](https://github.com/SparkDevNetwork/Rock-ChMS/wiki/UI-Toolkit#Rock:Grid) retrieving multiple settings for the current block's filter preferences previously stored for the current user.  They can all be fetched by passing the setting's prefix to the `GetUserPreferences( string )` method:

```c#
	// all of the current user's grid-filter settings for this current block have this prefix:
	string settingPrefix = string.Format( "grid-filter-{0}-", this.BlockId );
	
	foreach ( var userPreference in GetUserPreferences( settingPrefix ) )
	{
	   // key
		 string key = userPreference.Key
		
		 // value
		 string val = userPreference.Value
		
		 //...
	}
```
