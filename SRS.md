###Shift It Easy - SRS
  
##1.Introduction
1.1 - Goal -

 *The product: "Shift It Easy" - The product that will organize the shift management.

 *The development environment - The product will serve the gynecology department at Hadassa Har-Hazofim Hospital.

 *The product will improve the unorganized shift management process.

 *The product won't organize the schedule itself, but will help the shifts manager place the fit employees on the fit shift as he wish consider on the employee's constrains.

 *The main advantages of "Shift It Easy" are: simple interface, availability, saves time.

 *Our client: The head nurse of Hadassa Har-Hazofim gynecology department as the shifts manager and 
the department nurses as the employees.

1.2 - Scope - 

The product is an opportunity to simply the scheduling process that the shifts manager does manually most of the time.<br/> The idea is to help him to do it with his own judgment while giving feedback on his decisions. <br/> The system won't make the schedule.
The product will use google cloud datastore system as the database that contains the users info, the employees constrains and the schedule eventually, also the product will have to be reliable and secure the users data so no one but them will be able the send constrains and no one will be have an access to the scheduling platform but the manager.  

1.3 - Terms -

<u>"Shifts manager"</u> - The person that make the schedule consider on the employees constrains.

<u>"Employees"</u> - The crew that work on the shifts, those who have their constrains and let the shifts manager know every 2 weeks which shifts they prefer to work on and which not for the next 2 weeks.

1.4 - Review -  

The rest of this document will discuss the possible using cases that the product might face, the "users stories" that demonstrate them using the system and that way we'll be able to figure future problems and solve them in advance.
The document also focus on the products requirements.       

##2.Use Cases
     
 * [_**User Cases**_](https://github.com/tzuria/Shift-It-Easy/wiki/Use-Cases)             

##3.User Stories


| US# | Story | Description |
|---|---------|-------------|
| US1 | Create shift schedule with minimum interference | As a shift manager that wastes a lot of time on making shift schedules every two weeksת I want a simple tool that will help me to organize the schedule shifts base on employees constraints|
| US2 | Manager can add or remove employees | As a manager I have the ability to give permissions to a new employee or remove employee that left the work|
| US3 | See the previous schedules  | As a shift manager I want to see the previous week schedule so one employee will not work harder then an other|
| US4 | Make simple user interface for login page | As an employee and as a shift manager I want a friendly user interface when I log in|
| US5 | Submit my constraints | As an employee having commitments , family and everyday errands a want submit my constraints for next two weeks so I can plan things|
| US6 | Having easy access to my schedule from devices with Internet connection | As an employee having "Shift it easy" work as a web application, it would make my schedule accessible from everywhere with an internet access without a problems|
| US7 | Make website with minimalistic design | As an employee I don't want a lot buttons and icons when I use the web application|
| US8 | See the Biweekly shifts schedule schedule on web application any time | As an employee I may forget when I have a shift at work and I want to be able to see it when I want|