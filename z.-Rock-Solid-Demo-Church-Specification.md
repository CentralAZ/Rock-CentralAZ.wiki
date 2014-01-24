These are the specifications for the Rock Solid demo church and sample data we're planning that people can use when explaining or building tutorials.  This is Rock's "Northwind" type sample data: [`/Dev Tools/Sql/_com_rocksoliddemochurch_spCreateSampleData.sql`](https://github.com/SparkDevNetwork/Rock/blob/develop/Dev%20Tools/Sql/_com_rocksoliddemochurch_spCreateSampleData.sql)

## Names
The initial set of names of are below.  The 250 remaining names can be initially randomly generated (like we do in the Populate_Plethora_of_Person_wRandomNames.sql script) but once generated it must become a static list of known names.

+ **Ted Decker** age 38 married to **Cindy** Age 37 with kids **Noah** 10 and **Alexis** 7
+ **Alisha Marble** age 48 married to **Bill** Age 50

Attached are the photos of the key people (Alisha and Ted). Other photos can be used legally from http://uifaces.com/authorized.  You’ll have to dig pretty deep to get good ones though.

## Families
Families should pattern blended situations with a couple of kids in both families.  Try to pattern some of the odd cases as I’m sure they will become known use cases to test with.

+ Blended Example #1 – Dual Famlies
  + Ben Jones (single after the divorce)
Age 36
http://uifaces.com/jonathansimmons

  + Jim Simmons
Age 35
http://uifaces.com/andrewarrow

  + Sandy Simmons (formerly Sandy Jones, remarried)
Age 34
http://uifaces.com/dutchnadia

  + Brian Age 6 (see photo attached)

Should be linked to both the Jones Family and Simmons family to model one type of blended family. Brian has a relationship of “Step-Child” to Jim (and reverse relationship of “Step Parent” back from Jim to Brian)

+ Blended Example #2 – In one family with relationships
  + Craig Lowe
Age 37
http://uifaces.com/SlaapMe

  + Tricia Lowe (married Craig after divorce)
Age 35
http://uifaces.com/uxpiper

  + Mariah Jackson
http://uifaces.com/joannefournier
Age 37
Was married to  Craig now has sole custody of Madison

  + Madison Lowe
Attached (filename is girl)
Age  7

Madison is only in a family with Mariah but has the relationship of “Allow check-in by” to Craig (with reverse relationship back).

TODO: one of these families should be "new" and one (or more) of these families should be no-longer-attending due to family moving, misc-dropp-off, etc. (and their attendance data should reflect this too).

## Duplicates

Some records will need to be duplicates too in order to illustrate and show how merging works in Rock. 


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

Below are 250+ more random addresses from around the demo church address.

### 257 Random Addresses Near Demo Church

+ 10225 W Camelback Rd # 21 , Phoenix , AZ
+ 10225 W Camelback Rd # 35 , Phoenix , AZ
+ 10305 W Monterosa Ave , Phoenix , AZ
+ 10601 N 32nd Dr , Phoenix , AZ
+ 10617 N 37th Ave , Phoenix , AZ
+ 10623 N 18th Dr , Phoenix , AZ
+ 10638 N 16th Ave , Phoenix , AZ
+ 10806 N 33rd Ave , Phoenix , AZ
+ 10822 N 17th Dr , Phoenix , AZ
+ 10828 N Biltmore Dr APT 109 , Phoenix , AZ
+ 10828 N Biltmore Dr APT 117 , Phoenix , AZ
+ 10828 N Biltmore Dr APT 157 , Phoenix , AZ
+ 10828 N Biltmore Dr APT 239 , Phoenix , AZ
+ 11012 N 34th Ave , Phoenix , AZ
+ 11016 N 28th Ave , Phoenix , AZ
+ 11022 N 35th Dr , Phoenix , AZ
+ 11026 N 28th Dr UNIT 20 , Phoenix , AZ
+ 11026 N 28th Dr UNIT 29 , Phoenix , AZ
+ 11026 N 28th Dr UNIT 30 , Phoenix , AZ
+ 11026 N 28th Dr UNIT 46 , Phoenix , AZ
+ 11038 N 28th Dr # 122 , Phoenix , AZ
+ 11038 N 28th Dr UNIT 118 , Phoenix , AZ
+ 11042 N 28th Dr UNIT 235 , Phoenix , AZ
+ 11044 N 28th Dr UNIT 237 , Phoenix , AZ
+ 11048 N 28th Dr UNIT 245 , Phoenix , AZ
+ 11048 N 28th Dr UNIT 345 , Phoenix , AZ
+ 11048 N 28th Dr , Phoenix , AZ
+ 11443 N 25th Ave , Phoenix , AZ
+ 11444 N 28th Dr APT 6 , Phoenix , AZ
+ 11445 N 30th Ave , Phoenix , AZ
+ 11449 N 30th Ave , Phoenix , AZ
+ 11612 N 20th Ave , Phoenix , AZ
+ 11624 N 31st Dr , Phoenix , AZ
+ 11666 N 28th Dr UNIT 105 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 113 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 192 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 215 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 236 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 244 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 254 , Phoenix , AZ
+ 11666 N 28th Dr UNIT 295 , Phoenix , AZ
+ 11827 N 33rd Cir , Phoenix , AZ
+ 11833 N 40th Dr , Phoenix , AZ
+ 11839 N 40th Dr , Phoenix , AZ
+ 12201 N 29th Ave , Phoenix , AZ
+ 12224 N 25th Ave , Phoenix , AZ
+ 12227 N 30th Ave , Phoenix , AZ
+ 12235 N 25th Ave , Phoenix , AZ
+ 12245 N 41st Ave , Phoenix , AZ
+ 12445 N 21st Ave UNIT 29 , Phoenix , AZ
+ 12446 N 36th Dr , Phoenix , AZ
+ 12606 N 20th Dr , Phoenix , AZ
+ 12620 N 38th Ave , Phoenix , AZ
+ 12631 N 17th Ave , Phoenix , AZ
+ 12648 N 17th Ave , Phoenix , AZ
+ 12648 N 32nd Ave , Phoenix , AZ
+ 12819 N 17th Ave , Phoenix , AZ
+ 12833 N 40th Dr , Phoenix , AZ
+ 13015 N 33rd Ave , Phoenix , AZ
+ 13025 N 36th Dr , Phoenix , AZ
+ 13219 N 31st Dr , Phoenix , AZ
+ 13222 N 26th Dr , Phoenix , AZ
+ 13230 N 34th Dr , Phoenix , AZ
+ 13236 N 17th Ave , Phoenix , AZ
+ 13249 N 33rd Ave , Phoenix , AZ
+ 13409 N 24th Ln , Phoenix , AZ
+ 13423 N 37th Ave , Phoenix , AZ
+ 13432 N 18th Ave , Phoenix , AZ
+ 13432 N 31st Ave , Phoenix , AZ
+ 13436 N 18th Dr , Phoenix , AZ
+ 13614 N 18th Ave , Phoenix , AZ
+ 13615 N 24th Ave , Phoenix , AZ
+ 13617 N 19th Ave , Phoenix , AZ
+ 13635 N 32nd Dr , Phoenix , AZ
+ 13636 N 18th Dr , Phoenix , AZ
+ 13652 N 40th Dr , Phoenix , AZ
+ 13658 N 21st Ave , Phoenix , AZ
+ 1543 W Joan De Arc Ave , Phoenix , AZ
+ 15430 N 25th St APT 112 , Phoenix , AZ
+ 1548 W Sahuaro Dr APT 2 , Phoenix , AZ
+ 1610 W Becker Ln , Phoenix , AZ
+ 1633 W Andora Dr , Phoenix , AZ
+ 1649 W Cholla St , Phoenix , AZ
+ 1649 W Pershing Ave , Phoenix , AZ
+ 1712 W Voltaire Ave , Phoenix , AZ
+ 1716 W Cortez St UNIT 216 , Phoenix , AZ
+ 1716 W Cortez St UNIT 245 , Phoenix , AZ
+ 1716 W Cortez St , Phoenix , AZ
+ 1722 W Aster Dr , Phoenix , AZ
+ 1727 W Wood Dr , Phoenix , AZ
+ 1733 W Voltaire Ave , Phoenix , AZ
+ 1809 E Marco Polo Rd , Phoenix , AZ
+ 1819 W Cholla St , Phoenix , AZ
+ 1901 W Eugie Ave , Phoenix , AZ
+ 1950 W Aster Dr # 1030 , Phoenix , AZ
+ 1950 W Aster Dr # 1032 , Phoenix , AZ
+ 1950 W Aster Dr # 1036 , Phoenix , AZ
+ 1950 W Aster Dr # 1040 , Phoenix , AZ
+ 2 Biltmore Est UNIT 100 , Phoenix , AZ
+ 2 Biltmore Est UNIT 102 , Phoenix , AZ
+ 2 Biltmore Est UNIT 202 , Phoenix , AZ
+ 2010 W Wood Dr , Phoenix , AZ
+ 2027 W Lupine Ave , Phoenix , AZ
+ 2031 W Windrose Dr , Phoenix , AZ
+ 2032 W Cactus Rd APT A , Phoenix , AZ
+ 2032 W Cactus Rd , Phoenix , AZ
+ 2034 W Cactus Rd APT C , Phoenix , AZ
+ 2039 E Heartwood Ln , Phoenix , AZ
+ 2041 E Heartwood Ln , Phoenix , AZ
+ 2043 E Heartwood Ln , Phoenix , AZ
+ 2045 E Heartwood Ln , Phoenix , AZ
+ 2049 W Joan De Arc Ave , Phoenix , AZ
+ 2065 E Heartwood Ln , Phoenix , AZ
+ 2113 W Lupine Ave , Phoenix , AZ
+ 2122 W Poinsettia Dr , Phoenix , AZ
+ 21255 N 36th Pl , Phoenix , AZ
+ 2131 W Cholla St , Phoenix , AZ
+ 2143 W Eugie Ave , Phoenix , AZ
+ 2202 W Sunnyside Dr , Phoenix , AZ
+ 2210 W Wethersfield Rd , Phoenix , AZ
+ 2234 W Laurel Ln , Phoenix , AZ
+ 2242 W Windrose Dr , Phoenix , AZ
+ 2250 W Altadena Ave , Phoenix , AZ
+ 2250 W Larkspur Dr , Phoenix , AZ
+ 2250 W Sierra St , Phoenix , AZ
+ 2301 W Bloomfield Rd , Phoenix , AZ
+ 2302 E Curnow Dr , Phoenix , AZ
+ 2315 N 52nd St UNIT 145 , Phoenix , AZ
+ 23221 N 40th Way , Phoenix , AZ
+ 2324 W Shaw Butte Dr , Phoenix , AZ
+ 2338 W Cortez St , Phoenix , AZ
+ 2339 W Shaw Butte Dr , Phoenix , AZ
+ 2409 W Lupine Ave , Phoenix , AZ
+ 2419 W Laurel Ln , Phoenix , AZ
+ 2424 W Laurel Ln , Phoenix , AZ
+ 2427 W Sweetwater Ave , Phoenix , AZ
+ 2514 W Pershing Ave , Phoenix , AZ
+ 2607 W Pershing Ave , Phoenix , AZ
+ 2640 W Wood Dr , Phoenix , AZ
+ 2641 W Sweetwater Ave , Phoenix , AZ
+ 2800 W Sahuaro Dr, Phoenix, AZ
+ 2907 W Windrose Dr , Phoenix , AZ
+ 2917 W Charter Oak Rd # 1 , Phoenix , AZ
+ 2918 W Sierra St , Phoenix , AZ
+ 3005 W Sierra St , Phoenix , AZ
+ 3009 W Orangewood Ave , Phoenix , AZ
+ 3016 W Mescal St , Phoenix , AZ
+ 3023 W Clinton St , Phoenix , AZ
+ 3023 W Windrose Dr , Phoenix , AZ
+ 3029 W Shaw Butte Dr , Phoenix , AZ
+ 3033 W Columbine Dr , Phoenix , AZ
+ 3040 W Columbine Dr , Phoenix , AZ
+ 3115 W Cactus Rd , Phoenix , AZ
+ 3120 W Sahuaro Dr , Phoenix , AZ
+ 3124 W Desert Cove Ave , Phoenix , AZ
+ 3125 W Cortez St , Phoenix , AZ
+ 3139 W Bloomfield Rd , Phoenix , AZ
+ 3141 W Surrey Ave , Phoenix , AZ
+ 3162 W Altadena Ave , Phoenix , AZ
+ 3224 W Sahuaro Dr , Phoenix , AZ
+ 3226 W Sharon Ave , Phoenix , AZ
+ 3239 W Mescal St , Phoenix , AZ
+ 3240 W Cholla St , Phoenix , AZ
+ 3240 W Mescal St , Phoenix , AZ
+ 3245 W Corrine Dr , Phoenix , AZ
+ 3247 W Mercer Ln , Phoenix , AZ
+ 3301 W Windrose Dr , Phoenix , AZ
+ 3325 W Aster Dr , Phoenix , AZ
+ 3325 W Shaw Butte Dr , Phoenix , AZ
+ 3328 W Corrine Dr , Phoenix , AZ
+ 3401 W Rosewood Ave , Phoenix , AZ
+ 3402 W Columbine Dr , Phoenix , AZ
+ 3402 W Laurel Ln , Phoenix , AZ
+ 3402 W Lupine Ave , Phoenix , AZ
+ 3402 W Sierra St , Phoenix , AZ
+ 3424 W Bloomfield Rd , Phoenix , AZ
+ 3435 W Columbine Dr , Phoenix , AZ
+ 3442 W Sunnyside Dr , Phoenix , AZ
+ 3532 W Altadena Ave , Phoenix , AZ
+ 3536 W Sahuaro Dr , Phoenix , AZ
+ 3569 W Wood Dr , Phoenix , AZ
+ 3615 W Yucca St , Phoenix , AZ
+ 3620 W Shangri La Rd # A , Phoenix , AZ
+ 3620 W Shangri La Rd , Phoenix , AZ
+ 3626 W Windrose Dr , Phoenix , AZ
+ 3630 E Cat Balue Dr , Phoenix , AZ
+ 3646 W Cholla St , Phoenix , AZ
+ 3649 E Zachary Dr , Phoenix , AZ
+ 3670 E Zachary Dr , Phoenix , AZ
+ 3701 W Aster Dr , Phoenix , AZ
+ 3713 W Rosewood Ave , Phoenix , AZ
+ 3715 W Yucca St , Phoenix , AZ
+ 3717 W Columbine Dr , Phoenix , AZ
+ 3719 E Matthew Dr , Phoenix , AZ
+ 3725 W Shangri La Rd , Phoenix , AZ
+ 3730 W Shangri La Rd , Phoenix , AZ
+ 3750 E Matthew Dr , Phoenix , AZ
+ 3755 E Fairmount Ave , Phoenix , AZ
+ 3757 W Willow Ave , Phoenix , AZ
+ 3778 E Zachary Dr , Phoenix , AZ
+ 3802 W Wethersfield Rd , Phoenix , AZ
+ 3807 W Sweetwater Ave , Phoenix , AZ
+ 3825 W Sahuaro Dr , Phoenix , AZ
+ 3826 W Wethersfield Rd , Phoenix , AZ
+ 3837 W Charter Oak Rd , Phoenix , AZ
+ 3902 W Joan De Arc Ave , Phoenix , AZ
+ 3910 W Wood Dr , Phoenix , AZ
+ 3912 W Surrey Ave , Phoenix , AZ
+ 3918 W Paradise Dr , Phoenix , AZ
+ 3926 W Voltaire Ave , Phoenix , AZ
+ 3927 W Mercer Ln , Phoenix , AZ
+ 3935 E Rough Rider Rd UNIT 1232 , Phoenix , AZ
+ 3935 E Rough Rider Rd UNIT 1247 , Phoenix , AZ
+ 3935 E Rough Rider Rd UNIT 1251 , Phoenix , AZ
+ 4001 W Desert Cove Ave , Phoenix , AZ
+ 4014 E Walter Way , Phoenix , AZ
+ 4021 E Hashknife Rd , Phoenix , AZ
+ 4023 E Casitas Del Rio Dr , Phoenix , AZ
+ 4025 W Corrine Dr , Phoenix , AZ
+ 4036 W Lupine Ave , Phoenix , AZ
+ 4062 W Mercer Ln , Phoenix , AZ
+ 4125 W Altadena Ave , Phoenix , AZ
+ 4129 W Charter Oak Rd , Phoenix , AZ
+ 4132 W Sweetwater Ave , Phoenix , AZ
+ 4145 W Paradise Dr , Phoenix , AZ
+ 4146 W Columbine Dr , Phoenix , AZ
+ 4151 W Bloomfield Rd , Phoenix , AZ
+ 4151 W Paradise Dr , Phoenix , AZ
+ 4157 W Columbine Dr , Phoenix , AZ
+ 4206 W Garden Dr , Phoenix , AZ
+ 4216 W Willow Ave , Phoenix , AZ
+ 4225 E Mcdowell Rd, Phoenix, AZ
+ 4435 E Angela Dr , Phoenix , AZ
+ 4439 E Angela Dr , Phoenix , AZ
+ 4702 E Clarendon Ave , Phoenix , AZ
+ 4924 N 108th Dr , Phoenix , AZ
+ 4931 E White Gates Dr , Phoenix , AZ
+ 5010 N 34th St # 3 , Phoenix , AZ
+ 5010 N 34th St , Phoenix , AZ
+ 513 E Ames Pl # 7 , Phoenix , AZ
+ 517 E Ames Pl , Phoenix , AZ
+ 521 E Ames Pl , Phoenix , AZ
+ 525 E Ames Pl , Phoenix , AZ
+ 5301 E Wonderview Rd , Phoenix , AZ
+ 5350 E Deer Valley Dr UNIT 1260 , Phoenix , AZ
+ 5350 E Deer Valley Dr UNIT 1263 , Phoenix , AZ
+ 537 E Ames Pl , Phoenix , AZ
+ 60 E Mitchell Dr , Phoenix , AZ
+ 6102 E Carnation Cir , Phoenix , AZ
+ 7821 W Pike Pl , Phoenix , AZ
+ 7822 W Palm Ln , Phoenix , AZ
+ 7834 W Holly St , Phoenix , AZ
+ 7841 W Pike Pl , Phoenix , AZ
+ 7855 N 20th Gln , Phoenix , AZ
+ 7859 N 20th Gln , Phoenix , AZ
+ 810 E Harmont Dr , Phoenix , AZ
+ 8196 W Lynwood St , Phoenix , AZ



## Roles
Both Alisha and Ted are “on staff” at the church “Rock Solid Church” so they are in the Staff Users group (group type Security Role).

## Attendance Data
We need 16 weeks of attendance data for families.  Jon’s thinking was that each family would have a percentage attendance rate. The sample data then would create attendance data based on this rate.  I would see that that attendance data is entered from the current data and goes backward 16 weeks so you get fresh data with every run. (? - Jon’s words)

The Decker family attends approximately 80% of the time but that drops to 50% during the summer months (Jul - Sep).  88% of the time they attend the 9:00am service on Sunday but occasionally attend the 10:30am due to their hectic life schedule.  They check-in typically 0-15 minutes early, but 1 out of 4 times they are 0-15 minutes late (arriving after the event start time).

## Other stuff (future TODO)
+ After check-in I think giving data would be next. Need something similar to map out different levels of giving.

+ Next up would be group data.  Need 10-15 "bible study groups".

+ More than anything we should make sure that our data tells stories.  You might even make some notes that we should read to get some of the back-story of the individuals.
