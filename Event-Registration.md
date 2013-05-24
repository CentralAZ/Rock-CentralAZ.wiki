

## Features:

    * shared attributes for person/member
    * discounts: code based, early bird
    * optional fees v0.5
    * partial payments? v2.0

## Architecture

Use Workflow under the covers to get a person "registered" (group member) for the group (event)

GroupType: is Event
* attribute: discount early bird percentage
* group member attribute: members will have cost (at time of registration)
* 

## Changes Required:
Add Group Member Attributes on the GroupType editor