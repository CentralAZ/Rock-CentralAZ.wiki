# Room & Resource Reservation Plugin
> Central Christian Church (AZ) and Bricks and Mortar

## Introduction
So you’ve gotten the room management plugin. It looks awesome and will help your organization, but you’re a little bit freaked out over all the new stuff. Not to worry, here’s a quick rundown of the new stuff that you’ll have access to.

## Terminology

### Reservations
A Reservation is what ties everything in this plugin together. The Reservation stores what date and time you are setting aside for your event, how many are attending, and any Locations or Resources that you’re reserving for those times.

### Locations
When we reserve things for an event we tend to reserve two types of things: rooms and objects. In this plugin, we represent that with Locations and Resources. A Location is a room, along with anything inside that room that cannot be moved, such as wall/ceiling mounted projectors or whiteboards. Since Rock already uses Locations to reflect your organization’s physical room structure for check-in, we use Locations as well. That way you won’t need to enter your room data into Rock a second time. 

### Resources
Unlike a Location, a Resource is something that can typically be moved from room to room. Tables or chairs are good examples of Resources. They also have a concept of quantity, so if you have 150 chairs, you can choose to reserve only 40 of them for an event. Unlike Locations, Resources are not already in Rock, so you’ll need to add them before you can start reserving them.  There is also a way to designate a resource as “Attached” but we’ll cover that later in this guide.

## Pages
### Room Management - Main Page
This is the hub page of the plugin, located under Intranet | Office Information | Room Management. It provides you with an overview of the current reservations, as well as links to pages where you can manage and search through them. Much like the calendar on Rock’s external website, this calendar is a highly customizable Lava block. You can dictate whether the small calendar is shown, what filters are displayed and how, what day the week starts on, and even customize how the reservations are displayed using your own Lava Templates.
  
For now, let’s take a closer look at the registrations when they’re displayed using the default lava:
 
1.	Name: The event’s name.
2.	Event Time: The time the event will happen.
3.	Reservation Time: The time that the locations and resources are to be reserved. It includes both the event time and setup/cleanup times.
4.	Locations: The locations the reservation will use. Approved item are shown with a checkmark.
5.	Resources: Any resources that will be used, with the quantity reserved in parenthesis. Approved items are shown with a checkmark.
6.	Setup: If a reservation has a setup diagram/photo, a thumbnail will appear here.
7.	Status: The approval status of the request.  Unapproved reservations appear in warning-yellow.
8.	Edit: Click here to edit the reservation.

### Reservation Detail Page
This page is where you can add, edit, and approve reservations. When you hit Save, the block will churn through the locations and resources you’ve requested and alert you to any that are already booked for the times you’ve requested.

 
1.	Event Name: The name of the event that you’re reserving locations / resources for.
2.	Campus: The campus that the reservation is associated with.
3.	Ministry: The ministry that is reserving the locations / resources. You can add to or edit the list of ministries shown here in the Admin Tools.
4.	Notes: Any additional notes go here.
5.	Number Attending: The number of people you expect to attend this event.
6.	Setup Photo: An optional photo/image showing the room setup for the event..
7.	Status: The status of the event. By default this is set to ‘Approved’ unless the location or room has an approval group or if a final approval group is setup (See Security/Approvals for details).
8.	Event Contact: Details about who will be on site during the event.
9.	Administrative Contact: Details on who should be contacted if there are questions about this event.
10.	Schedule: The event’s schedule. Whenever this or the setup / cleanup times are changed, the Location and Resource pickers are set to grey out any locations or resources that are unavailable for those times.
11.	Setup Time: The amount of time in minutes it will take to physically set up for the event.
12.	Cleanup Time: The amount of time in minutes it will take to tear down the event.
13.	Locations: Here you can select the locations you want to reserve for your event. Any locations already reserved for the time slot you’ve selected will be greyed out.
14.	Resources: Here you can select the resources and quantities of those resources that are reserved for the event. When you choose to add or edit a resource, this modal will appear:

 
1.	Resource: Any available resource will have the quantity available shown in parenthesis and any reserved resources will be greyed out.
2.	Quantity: The amount of that resource you want to reserve.

### Search Reservations Page
This page allows you do perform more advanced searches for the reservation you need than the main page allows for. You can search by time, name, ministry, resources or locations used, and even by creator. Once you find the reservation you’re looking for, simply click on the row and you’ll be directed to the detail page for that reservation.
 
### Available Resources Page
On this page you can search for resources and locations that are available during your event time. Once you’ve found the resource or location that you need, simply click it and you’ll be directed to the New Reservation page with that resource or location already entered in.
 
1.	Search For: Here you can switch between searching for Resources and searching for locations.
2.	Availability: This will display whether the Resource / Location is available, and how many are available in the case of Resources. If the item is reserved, this will display the reservation that has booked it.


### Admin Tools
Here is where you can edit how the Room Management system is set up.
 
1.	Resources: Here you can add and edit Resources to Rock.
2.	Resource Categories: If you want to add, edit, or remove the categories used to sort resources, do so here.
3.	Reservation Configuration: Here you can edit how reservations are set up.

### Reservation Configuration
Here you can fine-tune all the back-end settings for your reservations.
 
1.	Ministries: Here you can edit the list of ministries you can choose from when creating a reservation. Oftentimes organizations use different ministry structures for different tasks, so here we allow you to customize the ministry list for reservations. 
2.	Statuses: Here you can edit the statuses that a reservation can have, as well as the security roles that have access to those statuses. By default, all users have access to the ‘Needs Approval’ status, but only Room Management Administrators and Rock Administrators have access to the ‘Approved’ status, so only they can mark reservations as ‘Approved’.
3.	Workflow Triggers: If you want any workflows to fire off when events happen on a reservation, such as one being created or a status on one being changed, add them here.

## Administration
You should understand few more administrative details before you unleash your users on the new system.  Namely, how the reservation approval system works.

### Security / Approvals
Besides the basic security access used to grant your users to see the Resource Reservation system, three or four other pieces control the approval process for reservation: Locations, Resources, Final Approval Group and Super Admin Group.

| Item     |      Description |
|----------|:-------------:|
| Location |	Each location can have a particular group responsible for controlling the approval of reservations using the location. This is configured via the new Approval Group setting on the Location Detail page.|
| Resource |	Each resource can have a particular group responsible for controlling the approval of reservations using the resource. This can be configured via the Approval Group setting on the Resource Detail page.|
|Final Approval Group |	If your organization always wants a particular group to perform the final approval of all reservations, the Final Approval Group setting on the New Reservation page controls this feature.|
|Super Admin Group |	This setting on the New Reservation page controls the super-admin group that can force approve / deny status on reservations, such as a facilities team.|

We recommend using the least restrictive settings, such as only putting Approval Groups on those locations and resources that absolutely must be approved by a person or group of people. However we believe these configuration options give you the ability to set up more a more extensive approval system.
You are all set! Now you are ready to start using the Room & Resource Reservation Plugin.

## Reporting Bugs
If you run into a bug that you would like to report, please do so on the CentralAZ Issues page: https://github.com/CentralAZ/Rock-CentralAZ/issues
Simply prefix your issue with “[RR]” for Resource Reservation.
