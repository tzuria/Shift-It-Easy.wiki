2.1 - Table of actors and their goals -

|Actors Name|Goals|
|---|---------|
|Employees|To Submit their shift scheduling constraints easily any time, and any place|
|Shift Manager|To make effective Shift-Schedule, considering employees constraints as much as possible| 
|The Organization that work with shifts management|To save time, money, facilitate the employees and especially make sure that everything will work properly|

*The organization that work with us currently is Gynecology department of Hadassa Har-Hazofim hospital. 

2.2 - UML Diagram - 

![Diagram](http://s6.postimg.org/wclmiglgh/UML1.png)

2.3 - Main formal use cases -

|Scenario Name| UC1. Constraint Submission |
|---|---------|
|Main player|"Employees"-The crew members who work on shifts|
|Goal|Get the shifts that he/she prefers| 
|Scope and Level|Shifts schedule, client|
|Interested and interests|Employe - get the shifts that he/she prefers|                     
|Description|The employee choose for each shift if he "Want to work"\"Prefer not to"\"Can't" or leave the slot empty which means he/she doesn't care, can work but not necessarily want to| 
|Trigger| The employee want the manager to consider his constrains whlie making the schedule |
|Prerequisite|Employee logged in to the system|
|Conditions of Successful Finish| The employee receives a schedule that fit to the constrains he submitted| 
|Conditions of Failure Finish|The employee receives a schedule that not consider his constrains what so ever|
|Significant Scenario Success|1. Employee log in with his username and password.|
||2. The employee reaches the Bi-weekly shift schedule of the current and next week.|
||3. By pressing "constraints input" he will enter to new page of constraints submition, where he also can see the deadline of submission.|
||4. Employee can fill his constraints by his preferences, he will have the option of choosing from several modes: want, prefer not, can not, or leave blank preference.|
||5. From now on the employee can save his constraints without sending them yet to the shift-manager in a "save" button ,or finally send his constraints to the shift-manager by "submit" button (knowing that pressesing "submit" will not allow him change his constraints anymore).|
|Extensions (Errors)|The system is not painting the constraint in a right color or not paint it at all |
||The system recorded two constraints at the same time|
||The user doesn't get the schedule with the constrains he submitted earlier|
|Alternative Scenarios||


|Scenario Name| UC2. Organize Shifts Schedule|
|---|---------|
|Main player|"Shifts manager"|
|Goal|Make schedule consider on the employees constrains| 
|Scope and Level|Shifts schedule, main client|
|Interested and interests|Shifts manager - make the schedule in a fast and simple way|
|Description|Shifts manager on his home page can see the next 2 weeks schedule table, on each shift cell there will be the names of the crew members that assigned to the specific shift. Click on the shift cell will take the manager to the shift page, there will be a list of the employees and their names will be painted according to their constrains, according to that, the manager will assign the right employees in the way he decide| 
|Trigger| The shift manager would like to make the schedule as fast as possible and make the employees as satisfied as possible|
|Prerequisite|Employee loged in to the system|
|Conditions of Successful Finish|Shifts manager succeed to take into account most of the employees constraints| 
|Conditions of Failure Finish|Shifts manager fails to take into account most of the employees constraints|
|Significant Scenario Success|1. Shifts manager log in with a username and password.|
||2. Shifts manager reaches the Bi-weekly shift schedule of the current and next week.|
||3. Shifts manager can add a new employee that was hired, or by pressing on a slot, he will get to a new page where he can organize the day shifts considering employees constraints.|
||4. Shifts manager can save Bi-weekly shift schedule without sending it to the employees and he can send the organized schedule for the next 2 weeks after the deadline of employees submition is over, that the Employees will see it. |
|Extensions (Errors)||
|Alternative Scenarios||