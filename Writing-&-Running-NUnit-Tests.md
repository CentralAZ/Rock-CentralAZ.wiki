[Phil Haack](https://github.com/Haacked) made a [blog post](http://haacked.com/archive/2012/01/01/structuring-unit-tests.aspx) in Jan 2012 about the Nuget team's test structure. We thought it was pretty awesome, so we're using it too.

## Tips for writing good automated unit tests with NUnit

* Keep them short and sweet.
* Limit them to 1-2 assertions per test.
* Structuring a Unit Test
	* Arrange
	* Act
	* Assert

## Running Unit Tests with NUnit Client

1. Go to [nunit.org's download page](http://www.nunit.org/index.php?p=download) and download the latest MSI installer.
2. Run the installer.
3. Rebuild the Rock solution in Visual Studio.
4. In the NUnit client open the `Rock.Tests.dll` under `\Rock.Tests\bin\debug`.
5. Once it's loaded, click the green "Play" button.