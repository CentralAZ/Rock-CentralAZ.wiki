## Introduction
The Accountability module will be used to keep track of group member’s weekly answers to questions (provided by the accountability group’s administrator).  The group administrators will be able to view reports showing some statistics about the relative health of each member of the group. 

##Back-End Pages
###Accountability Group Types Page
This page contains a list of all accountability group types. It is a child page to General Settings, for now. Put a GroupTypeList block here with the filter set to grouptypes with Purpose "Accountability Group", and set the detail page on the block to "Accountability Group Types Detail Page".
![](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/Documentation/AccountabilityGroupTypesPage.png)

###Accountability Group Types Detail Page
This page lets you manage an accountability group type. It is a child page to the previous one. It contains the following blocks, in order:
* AccountabilityGroupTypeDetail
* AccountabilityQuestionSummary
* GroupsOfGroupTypeList  

![](https://github.com/CentralAZ/Rock-CentralAZ/blob/central-develop/Documentation/AccountabilityGroupTypeDetailPage.png)

##Front-End Pages
###Accountability Groups Page
This page contains a list of all accountability groups. It is a child page to the Connect page. Put the AccountabilityGroupList block below any HTML content blocks you have on this page.
<- pic ->

###Accountability Group Detail Page