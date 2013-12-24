These are the specifications for the Rock Solid demo church and sample data we're planning that people can use when explaining or building tutorials.  This is Rock's "Northwind" type sample data.

## Names
The initial set of names of are below.  The 250 remaining names can be initially randomly generated (like we do in the Populate_Plethora_of_Person_wRandomNames.sql script) but once generated it must become a static list of known names.

+ **Alisha Marble** age 48 married to **Bill** Age 50
+ **Ted Decker** age 38 married to **Cindy** Age 37 with kids **Noah** 10 and **Alexis** 7

Attached are the photos of the key people (Alisha and Ted). Other photos can be used legally from http://uifaces.com/authorized.  You’ll have to dig pretty deep to get good ones though.

## Families
Families should pattern blended situations with a couple of kids in both families.  Try to pattern some of the odd cases as I’m sure they will become known use cases to test with.


## Phone Numbers
These can be initially randomly generated using (480)|(602)|(623) 555 - #### (excluding those listed below and 623-555-2444 since this is the demo church phone number).

+ Rock Solid Church: 623-555-2444
+ Ted Decker: 623-555-3322


## Addresses
+ Rock Solid Church:  3120 W Cholla St, Phoenix, AZ 85029 (the school CCV first started in).
+ Ted Decker: 11624 N 31st Dr, Phoenix, AZ 85029
+ Alisha & Bill Marble: 3002 W Lupine Ave, Phoenix, AZ 85029 33° 35.478', -112° 7.419'


Alisha & Bill Marble's local Bible study group member addresses:
+ Jack Harper:   11609 N 31st Ln, Phoenix, AZ 85029 33° 35.544', -112° 7.617'
+ William Jones: 3029 W Lupine Ave, Phoenix, AZ 85029 33° 35.461', -112° 7.483'
+ Dale Tucker: 3009 W Lupine Ave, Phoenix, AZ 85029 33° 35.458', -112° 7.432'
+ Brian & Becky Peterson: 3028 W Lupine Ave, Phoenix, AZ 85029 33° 35.478', -112° 7.479'
+ James & Nancy Sweeney: 11428 N 30th Ave, Phoenix, AZ 85029 33° 35.426', -112° 7.423'
+ Robert & Sheryl Tennant: 11462 N 30th Ln, Phoenix, AZ 85029 33° 35.486', -112° 7.503'


We don’t have any other addresses, but we want the families to live around the demo church address. Jon’s been getting a few sample addresses by going to Google maps and picking locations. It will reverse geo-code you an
address.  You may want to start creating an address list with several near the church and less and less as you go out.  This would pattern a real church.


## Roles
Both Alisha and Ted are “on staff” at the church “Rock Solid Church” so they are in the Staff Users group (group type Security Role).

## Attendance Data
This part is a bit sketchy…  We need 16 weeks of attendance data for families.  Jon’s thinking was that each family would have a percentage attendance rate. The sample data then would create attendance data based on this rate.  I would see that that attendance data is entered from the current data and goes backward 16 weeks so you get fresh data with every run. (? - Jon’s words)

## Other stuff (future TODO)
+ After check-in I think giving data would be next. Need something similar to map out different levels of giving.

+ Next up would be group data.  Need 10-15 "bible study groups".

+ More than anything we should make sure that our data tells stories.  You might even make some notes that we should read to get some of the back-story of the individuals.
