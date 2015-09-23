## Introduction
The Accountability module will be used to keep track of group member’s weekly answers to questions (provided by the accountability group’s administrator).  The group administrators will be able to view reports showing some statistics about the relative health of each member of the group. 

##Backend Pages
###Accountability Group Types List Page
This page contains a list of all accountability group types. It is a child page to General Settings, for now. Put a GroupTypeList block here with the filter set to grouptypes with Purpose "Accountability Group", and set the detail page on the block to "Accountability Group Types Detail Page".
<- pic ->

###Accountability Group Types Detail Page
This page lets you manage an accountability group type. It is a child page to the previous one. It contains the following blocks, in order:
* AccountabilityGroupTypeDetail
* AccountabilityQuestionSummary
* GroupsOfGroupTypeList  

<- pic ->

