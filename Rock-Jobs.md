Rock is using the open source [Quartz.NET job scheduling system](http://quartznet.sourceforge.net/) for handling longer running, recurring tasks (Job).  Although Quartz is complex and feature rich, you only need to know a few things to create a Job for Rock.

> NOTE: For shorter running, simple tasks, you can use [[Transactions|Performance-related-considerations#transaction-queue]].

# Writing a Rock Job

To create a custom Rock Job you only need to extend the `IJob` interface and implement the `Execute()` method.  You can also use `[BlockProperty]` to hold administrator configured settings/values for your job.

```c#
using Quartz;

[BlockProperty( 0, "My Property", "MyProperty", "General",
    "This would be the description of this property.", false, "100", "Rock", "Rock.Field.Types.Integer" )]

public class MyCustomJob : IJob
{
    public virtual void Execute( IJobExecutionContext context )
    {
        // get the stored configuration property
        JobDataMap dataMap = context.JobDetail.JobDataMap;
        int someNumber = Int32.Parse( dataMap.GetString( "MyProperty" ) );

        // TODO: your code that does something interesting
    }
}
```

# Installing Job Scheduler on a separate server

Download the Job Scheduler from Rock/Admin Tools/Power Tools/External Applications.

Install it on a server.

Copy the web.ConnectionString.config from your Rock website to the same directory that the service was installed.
\Program Files (x86)\Spark Development Network\Rock RMS Job Scheduler Service

Edit the RockJobSchedulerService.exe.config.  Make sure the app setting OrgTimeZone has the correct timezone.

Edit your Rock website web.config.  Change RunJobsInIISContext to false.
```xml
<add key="RunJobsInIISContext" value=“false" />
```

Start the service via Administrative Tools/Services.

If it has any issues starting you should see errors in the Event Viewer.

IIS job errors will be in the exception list in Rock Admin Tools/System Setting.