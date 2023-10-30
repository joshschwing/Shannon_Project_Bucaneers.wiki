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
![UMLPackage2 drawio (2)](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/ef74f3c4-0d91-49ea-9e7b-0ff73a3fb840)
### iii. Hardware/software mapping
![Deployment diagram drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/068a12a9-69fe-43aa-aabf-fc18bf603163)

### iv. Persistent data management
![Untitled Diagram drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/104157021/18f0ecbb-ba13-498a-a373-4d4acc38ba31)
### v. Access control and security
![RWE2 drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/46baa958-0bbf-4bfd-9530-d5169edf83d2)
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

# Subsystem services
Menu Tab Subsystem

![Menu-Subsystem](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/20fd314d-49c0-4a77-a9c1-ad7e87556d64)

Patient Search Subsystem (search field and results page)

![Patient-Search](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/2a08f953-d865-43d7-91de-f455cc29b366)

Patient Profile Subsystem

<img width="813" alt="Screenshot 2023-10-29 at 10 46 04 PM" src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/118304862/b5c384b9-0f96-4397-ba47-68727e29c299">

Urgent Alert Subsystem

<img width="258" alt="Screenshot 2023-10-29 at 10 47 42 PM" src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/118304862/6a11507d-a3ab-45bb-afb4-ebf9b9ca022a">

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
<img width="1135" alt="Screen Shot 2023-10-29 at 11 11 18 PM" src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e3d5c818-598c-4d74-b0e1-df267365ae53">
