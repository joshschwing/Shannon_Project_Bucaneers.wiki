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
### ii. Subsystem decomposition

A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.

### iii. Hardware/software mapping

A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.

### iv. Persistent data management

A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).

### v. Access control and security

Access matrix, which users access which parts of the software.

### vi. Global software control

Describe how the global software control is implemented. In particular, this section should describe how requests are initiated and how subsystems synchronize. This section should list and address synchronization and concurrency issues.

### vii. Boundary conditions

List and describe the boundary conditions: startup, shutdown, and error behavior of the system.

# 4. Subsystem services

[UML Class Diagram](https://sparxsystems.com/resources/tutorials/uml2/class-diagram.html) for each subsystem in 3.ii

# 5. Implementation

List the code structure (GitHub subfolders) here with brief description of each subfolder, and main responsible developers for each.

# Glossary

# Appendix. Project Plan

Project tasks (product backlog) and time needed to implement with a deadline. Include a snapshot view of the roadmap from project timeline.