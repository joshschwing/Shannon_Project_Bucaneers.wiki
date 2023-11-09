# Team: Bucaneers
## Members: Josh Schwing, Devoux Deysel, Tony Garcia, Adian Acosta
# 1. Introduction
### i. Purpose of the system
The purpose of this system is to provide patients with a seamless, hassle-free way to send important health data to their doctors and healthcare providers, and a quick, smart solution for those healthcare providers to analyze, sort, and receive alerts about concerning data.
### ii. Design goals
The design of this system is to have 2 different experiences for the 2 sides of this platform.

Patients will have an iPhone app that uploads data collected and pulled from Apple’s HealthKit system. This process should run seamlessly in the background, after initial set up of account and permissions.

Healthcare providers will have a web platform that dynamically adapts between mobile screen sizes, and desktop sizes. It will be compatible with all major, up to date web browsers. This side of the system will house most of our features, containing alerts for heartbeat abnormalities, falls, bad ECGs, etc., a patient search involving multiple criteria (name, PID, phone, email), and patient profiles to summarize a current health status, important details, and the most recently collected data for the patient.

### iii. Definitions, acronyms, and abbreviations
* User account view – the patient profile page that the healthcare provider uses to see data on a specific patient
* Dashboard – our “home page” or landing screen where the health care provider ends up after login, with quick access to important shortcuts, and important data preview
* “iOS Side/patient side” – the iPhone app the patient will be using that uploads their collected health data, silently in the background
* EHR System – Electronic Health Record System
* Patient Search – page used to search patients by name, PID, phone, email, either before a visit to gauge patient status, or if a patient calls asking about a health issue, or to gather more info in an emergency situation
* Urgent Alerts – This will be a notification style tab, showing incidents by severity and recentness. This will be things such as potential heart attack, hard fall, car crash, etc
* Patient profile – can be accessed from either search or from an alert notification. This page will contain basic info about the patient, like name, DOB, address, etc, as well as their past and most current health info, in spreadsheet of collect stats and data. There will also be a current health state estimation, based off of collected data, and any received incident type notifications.

### iv. References

* [Google Firebase Docs](https://firebase.google.com/docs)
* [Apple Healthkit Docs](https://developer.apple.com/documentation/healthkit)
### v. Overview
Our health data sync solution will provide useful tools for both patients and healthcare providers. This helps patients help their doctors help them, by always providing up to date, accurate health data from many fields, like heart rate, time spent standing, ECG, falls, and many other Apple Watch collectable data. Doctors can use this data from their patients’ everyday lives to gain a wholer idea of their health, their activity, and how to treat and take care of them.
# 3. Proposed software architecture
### i. Overview
Our system will consist of a few different databases. These databases are interacted differently across 2 types of accounts, Patient, and Healthcare provider (HCP). Patient accounts will link to a specific database profile, and will also constantly upload data to the database, through the patient side app. This will happen automatically. HCP accounts will have the ability moreso to access and view data, though some editable information will be available. This includes viewing patient health collection records, and viewing things like their own account info. They will also have some edit permission, such as change in the queue of patient alerts of if some notification has been enacted upon yet.

Parts of our system should work separately, so long as the data they need to access is present in the database, but functionally, they would not be used except for as a whole product. All parts will need live access to the database in order to function, though. All parts should also act with an account access necessary to interact the database in any meaningful way.

### ii. Subsystem decomposition
![UMLPackage3 drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/7c08f27b-6eb7-4e49-8aad-058b1f75a539)

### iii. Hardware/software mapping

![Deployment diagram drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/068a12a9-69fe-43aa-aabf-fc18bf603163)

### iv. Persistent data management

![drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/104157021/e2bc24ad-4a78-42cc-b639-f8f616a4118b)


### v. Access control and security

![Matrix drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/76b0a2b6-d191-48a1-8e62-48d56336ae20)
*It is very important that HPI(protected health information) is protected as per HIPPA regulation. This means that HPI being transferred from each system should be encrypted.

### vi. Global software control

Updated information gathered from the apple watch should be instantly uploaded to the database so that healthcare providers can view the current data. The alert system should be synched with health collection records so that if a patient crosses a health metric threshold an immediate notification will be generated for the responsible health care providers.

### vii. Boundary conditions

Startup Condition: 
        When a healthcare worker starts the web application, the application builder will run by running the screen manager and html file used to access 
        the login screen. The user will need to login with a unique id number and password that will be stored in the employee database. If the user is 
        new, they will need permission to create an account. The user will only be able to access the login subsystem until they're username and password 
        is verified through firebase. (e.g. Create account, Log in with username and password)

Shutdown Condition:
        The current user will be able to close to web application by simply closing the window on their browser. The user can also log out via the Log 
        Out button that can be accessed once the option button is clicked. The current state of the dashboard will be overruled and once the user logs in 
        again, he will start at the dashboard, but all changes the user made within the subsystems will be saved.

Error behavior:
        If the current user experiences a error while they are in the dashboard, they will be logged out automatically in order to protect the 
        confidentiality of user data. If the user experiences a error without the system but rather in a subsystem, they will be redirected back to the 
        login page to assure all user data is confidential for example when someone might be able to access their computer indirectly.

# 4. Subsystem services

Database

![Subsystem-Database](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/ce2cf795-d2e0-4d8c-98d6-712846fb4cb5)

Mobile App

![Subsystem-Mobile-App](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/ef63c03f-10fb-4d48-b85d-e22a3d47488a)

Server Control

![image](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/118304862/5d735ed3-85bb-4d40-b2fb-b0dbe1613617)

Web UI

![image](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/118304862/ca768497-03ec-4338-adb0-4f34fa032a72)


# 5. Implementation

Main (Defualt branch):
 - Iphone App: Contains all swift and firebase files to run the app on iphones. Josh will be responsible for most of the swift files using X and Mac.
 - Web App: Contains all swift and firebase files within a subfolder in order to transfer apple health kit data to our web application. All other html, css, and JavaScript files will also be within this subfolder. Devoux and Adian will be responsible for most of the HTML, CSS, and JavaScript code for the Dashboard and Login pages.
Test-branch - README, VSCode, and swift files implemented by all.

# Glossary
* **Apple HealthKit:** An API developed by Apple that lets developers create health and fitness apps that can share data with the official IOS Health application
* **Apple Watch health data:** information collected from Apple Watch devices, typically consisting of health and fitness metrics
* **Automatic background uploads:** Data from the Apple Watch is sent to the Shannon Health Sync system without user intervention
* **Docker:** A platform that enables developers to create, deploy, and run applications in containers
* **EHR System:** Electronic Health Record System, which is a digital version of a patient's traditional paper chart
* **Firebase Console:** A platform developed by Google backend services, including database storage
* **Functional requirements:** Statements about what the system should do. For Shannon Health Sync, these involve features related to accounts, dashboards, and patient monitoring
* **Google Firebase:** A platform developed by Google for creating mobile and web applications
* **HIPAA:** Health Insurance Portability and Accountability Act, a US law designed to provide privacy standards to protect patients' medical records and other health information
* **Implementation:** The process of making a system operational
* **Interface:** The point where two systems or subjects meet and interact
* **Non-functional requirements:** These define the system's properties and constraints, including usability, reliability, and performance
* **Open source software:** Software that comes with a license allowing users to view, modify, and distribute the code
* **Performance:** How well a system accomplishes its designated functions
* **Reliability:** The ability of a system to perform consistently under specific conditions
* **Shannon Data Storage and Security compliance:** The adherence to guidelines and standards set by Shannon for storing and securing data
* **Shannon Health Sync:** A system developed to monitor and protect health data from Apple Watch for both patients and healthcare providers
* **Supportability:** The ease with which a system can be maintained and supported
* **Usability:** The ease of use and learnability of a system or interface
* **User-friendly interface:** An interface that is intuitive and easy for users to navigate and use
* **Visual Studio Code:** A code editor developed by Microsoft
# Appendix. Project Plan

<img width="1120" alt="Screenshot 2023-11-07 at 7 29 20 PM" src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e9886153-e8e3-439b-8a08-5515f478319a">
