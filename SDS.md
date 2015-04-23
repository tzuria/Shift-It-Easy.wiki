###Shift It Easy - Software Design Specifications

##What in the page:
* according to the [use cases](https://github.com/tzuria/Shift-It-Easy/wiki/Use-Cases) and the user stories we described on the [SRS](https://github.com/tzuria/Shift-It-Easy/wiki/SRS) page before, we'll build a guideline scheme for our project.

* On this page we'll describe the structure of the project, the classes and the "basic" pages of the system itself (Employee page, Manager page, Schedule build).

* On the class diagram we'll describe the classes and the connection between them. 

The main goals of these design pages are:

a. Preparation for the realization of our software.

b. Help us to split the tasks of the implementation between team members.

c. Checking correctness of software design.

##Capabilities:

| Capability | Risk Level if not implemented | Capability description|
|------------------|------|-------------------------------------------------------------|
|log in|critical|The employee has to log in to the system in order to watch the current schedule and to add new constrains for the next schedule. The manager has to log in to the system in order to prepare the new schedule.|
|Add new constrain|critical|The employee that can't work all the time must report his constrains to the manager.|
|Watch the current schedule|critical|The employee and the manager need the ability to watch his schedule in order to remember when he need to come to work.|
|Add new employee|critical|The manager need the ability to add new employee to the system so the new employee could report his constrains.|
|Preparing the schedule easily|critical|The manager need to prepare the next schedule considering on the employee's constrains as easily as possible. That's the main goal of "Shift-It-Easy".|
|Delete Employee|critical|The manager need to delete employee that left the work place in order to eliminate the possibility to schedule him and in order to eliminate his ability to use the system.|

##[Deployment Diagram](https://github.com/tzuria/Shift-It-Easy/wiki/Deployment-Diagram)
Description of the hardware, devices and services that connect to the project system.

##[Class diagram & CRC cards](https://github.com/tzuria/Shift-It-Easy/wiki/Class-diagram-&-CRC-Cards)
Description of the system "players" and classes as cards that describe the responsibilities and collaborates of each one of those. 

##[Sequence Diagram](https://github.com/tzuria/Shift-It-Easy/wiki/Sequence-Diagram)
Description of interaction between two parts of the system that demonstrate one of the system operations.

##[Persistence](https://github.com/tzuria/Shift-It-Easy/wiki/Persistence)
Description of the system database.

##Non Functional Requests
(<b>Requirement:</b> Solution)</br>

* <b>Ease to use:</b> Simple interface that can be figured out quickly.</br>
* <b>Backup:</b> Save the previous and the current schedules, the constrains and the employees data.</br>
* <b>Flexibility:</b> The product can be change in order to serve different places with different kinds of shifts management.</br>
* <b>Compatibility:</b> Can be used on all kinds of browsers.</br>
* <b>Extensibility:</b> Can be improved depending on feedback.</br>
* <b>Privacy:</b> The employees constrains can be watched only by the manager and each employee can report only his own constrains.</br>

##Risks Management:
|Risk|Level of effect|Probability|Avoidance|Alternative option|
|-----|----------------|-----------|------------|--------------------|
|The customer doesn't figure how to use the system|High risk|Possible|Simple interface and instruction manuals|-|
|Lack of cooperation from the employees|High risk|High|The product is new, so in order to make it desirable, the interface we'll be simple, convenient and inviting|-| 
|Unstable web service|Low risk|Possible|Software testing and exceptions handling|-|
|Lack of time for complete|High risk|High|Split the work between the members|In case of lack of time, decide together what things are more important to finish and take care about those things first|-|
|Complicated database design|High risk|Low|discussing and build the database design together in order to find possible issues before we get lost|Using similar databases of similar projects as example and design a better database|  

##![User Manual](https://github.com/tzuria/Shift-It-Easy/wiki/User-Manual)