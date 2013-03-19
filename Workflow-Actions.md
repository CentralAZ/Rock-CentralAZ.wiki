Workflow might just be the best kept secret in Rock.  You've made it to level 303, so now you're ready to learn about this tech.  Interestingly enough, tapping into the workflow engine is actually very simple, but before we show you, let's just cover a few basics about Rock's workflow.

## Overview

A "workflow" is a set of one or more **Activities** (`WorkflowActivity`), and Activities are collections of one or more **Actions** (`WorkflowAction`).

Workflows are either **persisted** or **non-persisted**.  Persisted is what you think it is, so we won't belabor you with the obvious.  While persisted workflows are stored in the database, non-persisted workflow are not but are useful for real-time processing that is transient in nature -- for example like during a check-in operation.  When a non-persisted workflow Activities have completed the workflow is gone.

...and before you ask, yes, your custom actions can have attributes!  That's what makes Rock awesome.

# Example WorkflowAction

Your custom action's inherit `ActionComponent` (which is a custom MEF component class in Rock) and basically require you to implement the`Execute( action, entity, out errorMessages )` method.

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