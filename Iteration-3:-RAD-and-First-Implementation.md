# Team: Bucaneers
## Members: Josh Schwing, Devoux Deysel, Tony Garcia, Adian Acosta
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
* HIPAA: Health Insurance Portability and Accountability Act, a US law designed to provide privacy
standards to protect patients' medical records and other health information

### v. References
* [Google Firebase Docs](https://firebase.google.com/docs)
* [Apple Healthkit Docs](https://developer.apple.com/documentation/healthkit)
### vi. Overview
We are developing an application that collects, analyzes, and sorts user health data. This can be manually searched, but the processing of this data will do this job most of the time, bringing the most important and urgent data to the forefront, while also allowing a dataset for healthcare providers to evaluate before, and during patient visits.

# 3. Proposed system
### i. Overview
The goal of our system is to allow healthcare workers to monitor patients though a dashboard. This dashboard will display the patients heartrate, blood oxygen level, and overall determine the patient's current condition. This dashboard will be updated via the patient's apple watch health data allowing healthcare workers to receive live data. In addition the system proposed will allow healthcare workers to contact or send EMTS to patients should the need arise.
### ii. Functional requirements
- Allow healthcare workers to create account in order to view dashboard

- System should allow for password resets

- Dashboard should allow healthcare workers to monitor patients vitals

- Should allow patient to give consent to share their health information

- System should allow healthcare workers to contact patient 

- System should allow healthcare workers to sends EMTS should a critical patient have life-threatening vitals

- Healthcare workers should be able to access individual patient profiles, which include medical history and contact information.

- The system should send alerts and notifications to healthcare workers when vital signs are outside of normal ranges or when other predefined conditions are met.

- Healthcare workers should be able to communicate with patients through the system, such as sending messages or making voice or video calls. (most probably a feature that shannon could add via the ShannonApp)

- The system should provide historical data and trend analysis for each patient, helping healthcare workers track the patient's health over time.

- Patients already have access to their data since they can go into the apple health app where all data is collected and viewed.

- Scalability: The system should be designed to scale to accommodate a growing number of patients and healthcare workers.

- Data Backups and Disaster Recovery: The system should have regular data backups and a disaster recovery plan to ensure data integrity and availability. 

- The system should provide user support and training resources for healthcare workers to effectively use the platform. 

- System should generate reports of user data that will be displayed whenever a user clicks on a patients name after using the name search.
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

![Scenario RAD](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/c31c7771-1c8f-4037-9d6e-b614f6e4a15c)

b. Use case model

![270828957-f3356cc2-ff2a-4fa9-a586-9dd2f446867a-2](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/39e3ced9-ac99-4073-9f2e-ce412ef7d16b)

c. Object model

![273403149-d587ba27-4b47-44c2-9493-b9691c9c89ae](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/3ea21dc1-d877-4392-9637-1b15dcb664b9)

d. Dynamic model

![273475006-50cf56dc-c17b-4276-b6cd-8f983b18ac73](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/28717d15-f97a-4017-9e5d-741cb6a7a449)
![273474972-82d83142-f4a0-4b8b-afdd-45efe99fcd5a](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/f2d28bde-97d7-4bfa-8c59-1eed8d516331)

e. User interface—navigational paths and screen mock-ups
![DesktopUIPath](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/9cea57d5-f931-4179-92cf-d34c10f6c070)
![MobileUIPath](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/51f473b4-6d50-4947-b6eb-dec4fb86fff4)
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/6fa95be7-0997-45c8-a515-492cfcee0f57" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/889583d9-55f7-412d-b465-67b75ec6a294" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/d257dfae-c90a-49a9-abe8-5c07737440f0" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/00bb868c-4001-4bd1-ad37-190ff69403a3" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/4cd8ab77-67ab-4320-8956-e8edf5d2ed69" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/c7b22e19-1b8d-479d-ba22-a0b82bdf7a56" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/22d30cfb-c902-432a-899d-859622c18572" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/ce9be270-9873-4aa6-9e30-a51921f0dff2" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e418e022-c1be-450d-9de8-1ae249358b3b" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/3c0ddba1-226e-49e8-9dc7-d46880ce294c" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/f624f70e-9ad2-411b-920e-5dca4a45fc53" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/9924556a-b2ee-48df-a7d6-67e9645d58e1" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/7447d5ff-45bf-4716-adf3-9602235792bd" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/5c8c934f-3d51-4554-bd11-7bcb94baf2e1" width = "300">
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