Workflow might just be the best kept secret in Rock.  You've made it to level 303, so now you're ready to learn about this technology.  Interestingly enough, tapping into the workflow engine is actually very simple, but before we show you how, let's just cover a few basics about Rock's workflow.

## Overview

A "workflow" is a set of one or more **Activities** (`WorkflowActivity`), and Activities are collections of one or more **Actions** (`WorkflowAction`).

[[Attachments/Entities/workflow-overview.png]]

Workflows are either **persisted** or **non-persisted**.  Persisted is what you think it is, so we won't belabor you with the obvious.  While persisted workflows are stored in the database, non-persisted workflow are not but are useful for real-time processing that is transient in nature -- for example like during a check-in operation.  When a non-persisted workflow Activities have completed the workflow is gone.

## Workflow Activity

When a workflow is kicked off, each of its activities can be set to be "Activated" based on how it was configured in the Workflow (via the "Activated with Workflow" setting).  This will allow the people who create (or assemble) workflows to fire off several activities in parallel.

[[Attachments/Workflow/s_workflow-activities.png]]

## Workflow Action

Before you ask... yes, your custom actions can have attributes!  That's what makes Rock awesome.

Your custom actions will inherit `ActionComponent` (a custom [MEF](http://msdn.microsoft.com/en-us/library/dd460648.aspx) component class in Rock) and basically requires you to implement the`Execute( action, entity, out errorMessages )` method.

```csharp
    public class YOUR_ACTION : ActionComponent
    {
```

Ok, there is a bit more to it than that.  There is this tiny Managed Extensibility Framework (MEF) stuff you need to worry about too.  It what let's Rock find the custom actions you and others create.  Without going into the guts of MEF (which you are encouraged to [read about](http://msdn.microsoft.com/en-us/library/dd460648.aspx) if you like) you basically just have to decorate your class with an `Export` attribute and the `ExportMetadata` attribute which will set the `"ComponentName"` of your action.

```csharp
    [Export(typeof(ActionComponent))]
    [ExportMetadata("ComponentName", "Send Email")]
    public class SendEmail : ActionComponent
    {
```

### Methods

**`Execute( WorkflowAction, IEntity, out List<string> )`**

* **WorkflowAction** - this is the instance of the action being executed.
* **IEntity** - this is the entity that the action is operating against.
* **out List&lt;string&gt;** - this is a list of error messages you should add to in the event an error is encountered while trying to process the action.

### Example Custom Action

Here is a simple action that sends an email to a recipient with the name of the entity that the _action_ is being performed against.  It has several customizable attributes including one to set the recipient's email address and one to designate which email template to use.

```csharp
    [Description( "Email the configured recipient the name of the thing being operated against." )]
    [Export(typeof(ActionComponent))]
    [ExportMetadata("ComponentName", "Set Status")]
    [EmailTemplateField( "EmailTemplate", "The email template to send" )]
    [TextField( "Recipient", "The email address to send to" )]
    public class SendEmail : ActionComponent
    {
        /// <summary>
        /// Executes the specified workflow.
        /// </summary>
        /// <param name="action">The action.</param>
        /// <param name="entity">The entity.</param>
        /// <param name="errorMessages">The error messages.</param>
        /// <returns></returns>
        public override bool Execute( WorkflowAction action, IEntity entity, 
            out List<string> errorMessages )
        {
            errorMessages = new List<string>();
            var recipientEmail = GetAttributeValue( action, "Recipient" );
            var recipients = new Dictionary<string, Dictionary<string, object>>();
            var mergeObjects = new Dictionary<string, object>();

            if ( entity != null )
            {
                mergeObjects.Add( entity.GetType().Name, entity );
            }

            recipients.Add( recipientEmail, mergeObjects );
            Email email = new Email( new System.Guid( GetAttributeValue( action, "EmailTemplate" ) ) );
            email.Send( recipients );

            action.AddLogEntry( string.Format( "Email sent to '{0}'", recipientEmail ) );
            return true;
        }
    }
```

## Checkin Workflow

> TODO