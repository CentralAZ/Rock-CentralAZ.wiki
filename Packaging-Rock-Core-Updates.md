This is intended for internal use.  This page explains how official Rock-Update packages should be made and it also includes design notes and instructions regarding exporting pages, blocks, etc. from Rock.  This is for [Trello card #34](https://trello.com/c/E1f4xPzx) and [Trello card #133](https://trello.com/c/lDmdempX).


## Packaging Design Overview

An official Rock update (v1.0.3 for example) will consist of two NuGet packages. One will have "`RockChMS`" as the Id, and the other will have a unique Id (such as `RockUpdate-1-0-3`).  The `RockChMS` package will simply have a _dependency_ on the `RockUpdate-`* package, and the `RockUpdate-`* package _contents_ will include any changed file items for that update/release/patch.

> _Why_, you ask?  Why not just put all those items into one single `RockChMS` package?  This is because NuGet will remove all the items contained in the previous package's contents when it updates the package.  Each package would then need to include **every** Rock file/item and the patch too large. We wanted a patch to be a small delta of only the files that have changed since the last release.  Incidentally this is also why each update package must be uniquely named (Id).

With our approach, the `RockChMS` package will have a dependency on one `RockUpdate-`* package and then _that_ package will include a dependency on the immediate/prior `RockUpdate-`* package (recursively, all the way back to the first update.  You can see these relationships depicted in the following diagram:

[[Attachments/Exporting-and-Packaging/rock-package-chain.png]]

As time goes on, a Rock installation will be comprised of a single `RockChMS` package and all the delta/patch packages (`RockUpdate-1-0-0`, `RockUpdate-1-0-1`, `RockUpdate-1-0-2`, etc.) that lead up to that release.  Once installed the packages will be found inside the App_Data\packages folder (as defined in the `WebProjectManager` classes `GetWebRepositoryDirectory()` method.

So, the NuGet package metadata for a couple of updates might look something like this:

[![Caption](Attachments/Exporting-and-Packaging/s_rock-package-metadata.png)][img1]
[img1]: Attachments/Exporting-and-Packaging/rock-package-metadata.png

The RockUpdate **block** handles the update process.

> NOTE: NuGet packages with the Id of "RockChMS" or RockUpdate*" will be hidden in any other locations that list Rock packages (such as the PluginManager block).

**Regarding Uninstall**

Because Rock packages may occasionally contain embedded migrations inside the Rock.dll, it would be quite difficult to support a back-out or restore-to-previous-version type of system.


### Major, Minor, Patch Release

As mentioned in the [semantic versioning specification](http://semver.org), "patches" and "minor" releases should always be backward compatible.  A "major" release should only occur when Rock runs into the situation where backwards compatibility cannot be maintained.  Because of this, **we need to put safe guards into the RockUpdate block** to prevent a user simply from attempting to do a 'simple update' to a greater major version number (for example, from version 1.x.x to version 2.x.x or greater).

There should be no problems using this RockUpdate block approach to upgrade any minor or patch release of Rock.

The official "product version fullname" of Rock is noted inside the `AssemblyInfo.cs`.  This is the friendly name of the release/patch that the user sees on certain pages and can be obtained by calling the Rock.Version's `GetRockProductVersionFullName()` method.

```csharp
    [assembly: AssemblyInformationalVersion( "Rock Humphreys 0.1.0 (alpha)" )]
```

To get only the official version number call the Rock.Version's `GetRockProductVersionNumber()` method.

### RockChMS Package MetaData

* **Id:** - This must always be "RockChMS"
* **Version:** - This is the [semantic version](http://semver.org/) of the release.
* **Title:** - This should be a friendly name for the release (if any; otherwise Rock ChMS will suffice).
* **Summary/Description:** - This will be displayed to the user so they can understand more about the release.
* **Release notes:** - These will be displayed immediately following the install (if successful).
* **Dependencies:** - This should refer to the corresponding RockUpdate* package.

### RockUpdate Package MetaData & Package Contents

* **Id:** - This should be something that _starts with_ "RockUpdate".  The Id for each update should be unique unless you intend on it completely replacing the previous update.
* **Version:** - This is largely unused at this point, but it may make sense to simply use the same versioning as the corresponding RockChMS package.
* **Title:** - unused.
* **Package contents:** - the Rock.Version.DLL should always be included in the `lib` folder along with any other assemblies required with the release/patch.  All other content should be included under the NuGet `content` folder.  Any files that are to be deleted must be listed in a file called `App_Data\deletefile.lst`.  After installing, the RockUpdate block will remove each file listed in that file.

### Steps for Creating a Rock Update

I believe these will be the high level steps we'll need to follow when creating an official update:

1. Git pull.
2. Update the Rock.Version assembly with the official version name/number.  This can be done by running the the Rock.Version project in "Release" configuration along with the BuildServer=true parameter.  This is also done by our Jenkins build server.
3. Commit/tag the branch. (pending further analysis).
4. Get list of all files added/changed since last tag. This is something that the RockPackageBuilder project will do.
5. Create new nuget package with Id RockUpdate-#.#.# (or RockUpdate-#.#.#.# for alpha/beta releases) with contents from previous step. This is something that the RockPackageBuilder project will do.
6. Create new version of `RockChMS` package with dependency on previous step's package Id.  This is something that the RockPackageBuilder project will do.
7. Publish RockUpdate-#.#.# and then new version of RockChMS package to our 'update server'