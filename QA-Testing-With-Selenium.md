We're trying Selenium to do some QA during Alpha and Beta.  We have some [notes regarding the use of Selenium](https://github.com/SparkDevNetwork/Rock/tree/develop/Rock.Tests/SeleniumTestSuites) that you should follow.

## Submitting Selenium Tests Using Pull Requests (this section is in development and not complete)

1. Fork the SparkDevNetwork/Rock repo in your Github.
1. Clone your forked repo locally, with an upstream at SparkDevNetwork/Rock.

   > You will then have an origin at \<YourGithub\>/Rock and an upstream at SparkDevNetwork/Rock
1. Create and checkout a feature branch 

   > example: 'feature-\<initials\>-\<descriptiveName\>'
1. Build your tests.
1. When your tests are ready to submit, sync your fork (see: https://help.github.com/articles/syncing-a-fork/).
1. When finished, create a single commit with your changes.
1. Submit pull request.

## Needed Tests

Here are some tests you can put your initials on and submit a pull request for:

* Group Tests for type Small Group
   * add 5 people to a new group
   * edit/change the selected topic (Group Attribute Values) of a group
   * edit/add a location (Meeting Details) to be the Main Campus location (& verify)
   * edit/add a location (Meeting Details) to be a example address (& verify)
   * edit/add a location (Meeting Details) to be the a Member Location (& verify)
   * edit a group's Meeting Details and set/change their Group Schedule: Day of the Week and Time of Day

* People Tests

* Web Content Channel Tests

## Completed Tests

* DataViews Tests
    * Create DV Test Less Than Date
    * Create DV Test Equal to Date