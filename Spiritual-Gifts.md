##Introduction
The Spiritual Gifts test is used to help find a person's spiritual giftings.

##New in Spiritual Gifts
###Defined Type
**Spiritual Gifts**  
A defined type for a person's spiritual gifting, with the following values:
* Encouragement
* Giving
* Leadership
* Mercy
* Ministry
* Prophecy
* Teaching

###Person Attribute
There is now a new person attribute category *Spiritual Gifts*. This category contains an attribute for each of the seven spiritual gifts, as well as the last test save date and their gifting.

**Encouragement**  
An integer value representing the person's Encouragement score.

**Giving**  
An integer value representing the person's Giving score.  

**Leadership**  
An integer value representing the person's Leadership score.

**Mercy**  
An integer value representing the person's Mercy score.  

**Ministry**  
An integer value representing the person's Ministry score.  

**Prophecy**
An integer value representing the person's Prophecy score.

**Teaching**  
An integer value representing the person's Teaching score.

**Last Save Date**  
The last date the Spiritual Gifts test was taken.

**Gifting**  
The strongest spiritual gifting of a person.

###Person Badge
A new PersonBadge, *Spiritual Gift*, has been added, and links to the person's gifting results page.

###Workflow Type
A new Workflow Type, *Spiritual Gifts Request*, is used to request a person to take the test. This workflow can be started from the Person Profile Page, much like the DISC Personality test.

##Page Layout
###Spiritual Gifts Test
This page is under the external site's support pages, and contains the SpiritualGiftTest block.
![](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/Documentation/SpiritualGiftsTest.PNG)

###Spiritual Gifts Results
This page is under the PersonProfile page, and contains the SpiritualGiftResult block.
![](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/Documentation/SpiritualResult.PNG)

##Block Attributes
###SpiritualGiftTest
**Minimum Days to Retake**  
The number of days that must pass between instances of taking the test.

**Instructions**  
The instructions that are provided in the opening screen of the test.
