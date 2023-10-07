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
* For the patient side of the software, we will use an iPhone app, and Apple's HealthKit. The iPhone will already store health data collected by the watch, so no watch app is necessary, as the iPhone can upload the stored health data on its own. This app will be written in Swift.
* For the healthcare provider side, we will have the software be web based, therefore accessible from any device with a web browser, PCs, tablets, and smartphones. This is the software that will be used to view patient data and do most of the functions in our program. This side will be in HTML, CSS, and JavaScript.
* What both frontends will interact with will be our mySQL server backend. This will store all user data.

## 8. UML Class diagram(s):
![ShannonClassDiagram](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/d587ba27-4b47-44c2-9493-b9691c9c89ae)


## 9. Initial code:
* For this iteration the goals are to get everyone with a good development environment, getting familiar with the development stack you are using, and writing initial code.
* If you want to write some prototyping code to test some library or framework you are using, put it in a special spot in your Github repository, for example in a prototyping/ directory.
* You are required to have at least something there, including a hundred (or more) lines of original code. Please add a sentence or two to the wiki under this heading describing your initial implementation.
* All members of the group need to be able to have the dev stack stood up on their own development platform.
* Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.

## 10. Project Timeline:
https://docs.google.com/spreadsheets/d/1pTfUlz-M-5yAy4KIZiul3WzCFUBfKpo2IfmnTp-5J5M/edit#gid=0
![image](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/104157021/94d568c1-1dc6-40a8-ad25-7da26456b3e1)
