# Shannon Health App

## 1. Team Info:
* Team Name: Bucaneers
* Team Members: Devoux Deysel, Josh Schwing, Tony Garcia, and Jacob Olmos

## 2. Vision Statement:
The goal of this application is to make it easier for Shannon Health to be able to keep track of customers cardiac health and other health related information by using new technology in apple watches called ECG. Healthcare providers can identify inconsistent methods of measurements and overlooked abnormalities that could suggest underlying diseases under patients.

## 3. Feature List:
### Key Features:
* View notifications
* Patient Search
* Patient Profile View
* User (nurse/doctor/employee) account view
* Homepage/Dashboard showing quick links and critical alerts
### Planned:
### If time permits:
## 4. UML Use Case Diagram:
(old one as placeholder)


![](https://user-images.githubusercontent.com/104157021/270828957-f3356cc2-ff2a-4fa9-a586-9dd2f446867a.jpg)


## 5. Key use-cases:
Improved list of key use cases from the previous iteration.
(copy pasted list from it.1, needs more detail added)
* View notifications: including patient messages, critical alerts, and non critical alerts (notifications). Critical alerts would be those requiring immediate attention, such as phone call and possible ambulance via geolocation. The messages on this platform are not meant to serve as an instant messaging client, but rather as a way for patients to submit questions to healthcare professionals, or to request assistance.
* Patient Search, with search by name, DOB, Patient ID number, and phone number. This will display a list of all matches for the search criteria, as well as a general status of the patient determined via their health data collection (Critical, At Risk, Good, Great). The name on the search result page will also serve as a link to the patient's profile.
* Patient Profile View: each patients page will show information about them (age, sex, etc), contact info (phone, email, address), their health status (Critical, At Risk, Good, Great), as well as most recent collected health data. There will also be an option to link out to the provider's EHS for the patient account on there.
* User (nurse/doctor/employee) account view: this can be locked from editing by admin only, or allow for user to make minor changes to their account
* Homepage/Dashboard showing quick links and critical alerts: quick links will show links to the same links as the hamburger menu, and the critical alerts pane will show a condensed version of the critical alert page

## 6. Sequence Diagrams:
Key use-cases explained as sequence diagrams (a few of them) to identify key components of the system.

## 7. Architecture:
* For the patient side of the software, we will use an Apple Watch app, and iPhone, and Apple's HealthKit. This will be used to pull health data from the watch, and sync it to the patient's account on our database.
* For the healthcare provider side, we will have the software be web based, therefore accessible from any device with a web browser, PCs, tablets, and smartphones. This is the software that will be used to view patient data and do most of the functions in our program.
* What both frontends will interact with will be our mySQL server backend. This will store all user data.

<--- Include an architecture overview diagram (UML subsystem diagram) and its explanation, so we can see you have a basic understanding of the components and how they will interact.  --->
<--- Include a picture of how your stack will appear in deployment if it is not standard.  --->
<--- Discuss which architectural design pattern(s) you are following in your design (if any, among MVC, layered, client-server, repository, pipe-filter, etc.).  --->
<--- List all proposed frameworks and libraries you plan to use including web server, database, helper libraries such as JSON helper libraries, Google maps, Facebook API, etc. --->

## 8. UML Class diagram(s):
* The goal here is to make an initial crack at what the data structures and actions/methods will be for your application.
* You don't need the fanciest class diagrams but we do expect appropriate use of associations, including the multiplicity (0..n, 2, *, etc) and whole-part (diamond) annotations; use the proper arrow for inheritance; and, include fields not otherwise shown in the diagram as well as methods (no getters/setters, just meaty stuff) in the class box. Check this reference [design lecture notes](http://pl.cs.jhu.edu/oose/lectures/design.shtml#uml). Give examples and list the features of UML you need to use.
* The diagram(s) should be reasonably complete in that associations and actions (aka methods) alluded to in the use-cases/storyboards should be shown in the diagram.
* Keep the diagrams from becoming so big and the edges so tangled that it is not readable. An unreadable diagram is a useless diagram. For instance, don't include obvious stuff like getter/setter methods.
* Consider diagramming each package/component separately so there are many small diagrams instead of one large diagram.

## 9. Initial code:
* For this iteration the goals are to get everyone with a good development environment, getting familiar with the development stack you are using, and writing initial code.
* If you want to write some prototyping code to test some library or framework you are using, put it in a special spot in your Github repository, for example in a prototyping/ directory.
* You are required to have at least something there, including a hundred (or more) lines of original code. Please add a sentence or two to the wiki under this heading describing your initial implementation.
* All members of the group need to be able to have the dev stack stood up on their own development platform.
* Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.

## 10. Project Timeline:
* Make sure you have project backlog created in the Projects tab of your GitHub projects repo. Assign tasks to your team members.
* Make a project timeline chart (using google sheets) to show your project's planning of activities, dependencies, and task assignments. Add a snapshot of it here. Make sure that all task deadlines finish by the end of the semester before project presentation.
* Include the current snapshot of your project timeline here and also provide a link to your project time (Google Sheets?)