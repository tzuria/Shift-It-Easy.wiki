2.1 - Table of actors and their goals -

|Actors Name|Goals|
|---|---------|
|Employees|To Submit their shift scheduling constraints easily any time, and any place|
|Shift Manager|To make effective Shift-Schedule, considering employees constraints as much as possible| 
|Gynecology department of Hadassa Har-Hazofim hospital|To save time, money, facilitate the employees and especially make sure that everything will work properly|

2.2 - UML Diagram - 

![Diagram](http://s6.postimg.org/eaqti5m01/UML1.png)

2.3 - Main formal use cases -

|Scenario Name| UC1. Constraint Submission |
|---|---------|
|Main player|"Employees"-The crew that work on the shifts|
|Goal|Get the shifts that he/she required| 
|Scope and Level|Shifts schedule, client|
|Interested and interests|Employe - get the shifts that he/she required|                     
|Description|Employee submits his shifts constraints| 
|Trigger| Employees enter the system|
|Prerequisite|Employee loged in to the system|
|Conditions of Successful Finish| Eemployee receives a lot of the constraints that he submitted| 
|Conditions of Failure Finish|Eemployee didn't receives the constraints that he submitted|
|Significant Scenario Success|1.Employee log in with a username and password|
||2.The employee reaches the Bi-weekly shift schedule|
||3.Employee stroke his constraints|
|Extensions (Errors)|The system is not painting the constraint in a right color |
||The system recorded two constraints at the same time|
|Alternative Scenarios||


|Scenario Name| UC2. Organize Shifts Schedule|
|---|---------|
|Main player|"Shifts manager"|
|Goal|Make schedule consider on the employees constrains| 
|Scope and Level|Shifts schedule, main client|
|Interested and interests|*Shifts manager - make schedule consider on the employees constrains| 
|Description|Shifts manager organize shifts schedule considering employees constraints as possible| 
|Trigger| Employees organize the shifts schedule|
|Prerequisite|Employee loged in to the system|
|Conditions of Successful Finish|Shifts manager succeed to take into account most of the employees constraints| 
|Conditions of Failure Finish|Shifts manager fails to take into account most of the employees constraints|
|Significant Scenario Success|1. Shifts manager log in with a username and password|
||2. Shifts manager reaches the Bi-weekly shift schedule|
||3. Shifts manager organize the Bi-weekly shift schedule considering employees constraints|
|Extensions (Errors)||
|Alternative Scenarios||