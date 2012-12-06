Blocks and Pages have a feature which facilitates easily reading and saving user values (person settings/attributes). The base `Page` and `Block` classes have a `GetUserValue(string key)` and a `SetUserValue(string key, string value)` method that you can use in your blocks to save the _currently logged in user's_ preferences.

# GetUserValue

A user's settings can be retrieved and then used as seen in this example from the Rock Grid filter.  Here we see the [Rock:Grid](https://github.com/SparkDevNetwork/Rock-ChMS/wiki/UI-Toolkit#Rock:Grid) retrieving a collection of the current block's filter settings previously stored for the user:

```c#
    string keyPrefix = string.Format( "grid-filter-{0}-", rockBlock.CurrentBlock.Id );
    foreach ( var userValue in rockBlock.GetUserValues( keyPrefix ) )
    {
        _userValues.Add( userValue.Key.Replace( keyPrefix, string.Empty ), userValue.Value );
    }
```

# SetUserValue

A user's settings can be stored for later use. In this example you can see the [Rock:Grid](https://github.com/SparkDevNetwork/Rock-ChMS/wiki/UI-Toolkit#Rock:Grid) saving a collection of the current block's filter settings previously stored for the current user:

```c#
    private void SaveUserValues()
    {
        RockBlock rockBlock = this.RockBlock();
        if ( rockBlock != null )
        {
            string keyPrefix = string.Format( "grid-filter-{0}-", rockBlock.CurrentBlock.Id );

            foreach ( var userValue in _userValues )
            {
                rockBlock.SetUserValue( keyPrefix + userValue.Key, userValue.Value );
            }
        }
    }
```