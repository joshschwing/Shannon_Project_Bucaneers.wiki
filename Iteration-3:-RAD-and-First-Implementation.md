# 1. Introduction
### i. Purpose of the system
The purpose of Shannon Health Sync is to provide monitoring and protection of Apple Watch health data, to assist both patients, and healthcare providers.
### ii. Scope of the system
The goal in this project is not to make an all in one solution, but rather to have a robust, stable system to integrate into an existing one, providing data collection, automated monitoring, and alerts. Some of our main features will be:
* Automatic, background uploads of patient health data
* Accurate and quick monitoring system that sends alerts about concerning data
* Fast, lightweight UI for healthcare providers to navigate alerts, and search patient data

### iii. Objectives and success criteria of the project
* HIPAA and Shannon Data Storage and Security compliance
* User friendly interface for seamless navigation
* Alerts for healthcare providers about abnormal data, for either future investigation (declining calorie burn or less hours stood per day), or immediate intervention (detected a fall or drastic change in heart rate)
* Create an overall solution that helps healthcare providers help their patients

### iv. Definitions, acronyms, and abbreviations
* User account view – the patient profile page that the healthcare provider uses to see data on a specific patient
* Dashboard – our “home page” or landing screen where the health care provider ends up after login, with quick access to important shortcuts, and important data preview
* “iOS Side” – the iPhone app the patient will be using that uploads their collected health data, silently in the background
* EHR System – Electronic Health Record System

### v. References
* [Google Firebase Docs](https://firebase.google.com/docs)
* [Apple Healthkit Docs](https://developer.apple.com/documentation/healthkit)
### vi. Overview
We are developing an application that collects, analyzes, and sorts user health data. This can be manually searched, but the processing of this data will do this job most of the time, bringing the most important and urgent data to the forefront, while also allowing a dataset for healthcare providers to evaluate before, and during patient visits.
# 2. Current system
Our current system is to fill in a niche that is not currently occupied by any Shannon service. That is, a database program that collects patient smartwatch health data, processes it, and decides which data requires urgent or eventual attention. Our goal in this is to end up with a fast, easy to use frontend, with a scaleable backend that accurately and quickly sorts incoming patient data, so as to allow healthcare workers to respond immediately to potential emergencies.

# 3. Proposed system
### i. Overview
The goal of our system is to allow healthcare workers to monitor patients though a dashboard. This dashboard will display the patients heartrate, blood oxygen level, and overall determine the patient's current condition. This dashboard will be updated via the patient's apple watch health data allowing healthcare workers to receive live data. In addition the system proposed will allow healthcare workers to contact or send EMTS to patients should the need arise.
### ii. Functional requirements
Fr1. Allow healthcare workers to create account in order to view dashboard

Fr2. System should allow for password resets

Fr3. Dashboard should Allow healthcare workers to monitor patients vitals

Fr4. Should Allow Patient to give consent to share their health information

Fr5. System Should Allow healthcare workers to contact patient 

Fr6. System Should Allow healthcare workers to sends EMTS should a critical patient have life-threatening vitals
### iii. Non functional requirements
a. Usability: Shannon employees get to log in from a separate page. User can reset password and new users will be redirected to crate an account. 

b. Reliability: The user should be able to create an account, return to the login page, and access their account within minutes. Webpages return back to the login if any error occur to assure the safety of information and data.

c. Performance: Real time notifications and data updates will be required to stay up to date with current data.

d. Supportability: The goal of this web application is to be easy to navigate and use, but also easy to maintain. The app will be dynamic in nature and easy to access. The application will be easy to use on any web browser.

e. Implementation: Must be able to run on all web browsers especially google chrome and Microsoft Edge.

f. Interface: The interface of this application will be created using Visual Studio Code. All webpages can be used by the user to navigate the application. Firebase Console is the primary web-based interface for managing our project data. 

g. Packaging: The delivery of this project will be in the form of a web based application. A platform like Docker will be used to gather all files to provide the full deliverable.

h. Legal: Our project uses "open source software" that doesn't include any licenses as of yet. User data will be encrypted to ensure sensitive user information is safe from possible attackers. All other credit will be given where it is due to avoid copyright infringement. 

### iv. System models
a. Scenarios

b. Use case model

c. Object model

d. Dynamic model

e. User interface—navigational paths and screen mock-ups

# 4. Glossary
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