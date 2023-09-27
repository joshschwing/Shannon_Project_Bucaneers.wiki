# Shannon Health App:

***

## 1. Team Info:
* Team Name: Bucaneers
* Team Members: Devoux Deysel, Josh Schwing, Tony Garcia, and Jacob Olmos
## 2. Vision Statement:
The goal of this application is to make it easier for Shannon Health to be able to keep track of 
customers cardiac health and other health related information by using new technology in apple 
watches called ECG. Healthcare providers can identify inconsistent methods of measurements and 
overlooked abnormalities that could suggest underlying diseases under patients.
## 3. Feature List:
* View notifications
* Patient Search 
* Patient Profile View
* User (nurse/doctor/employee) account view
* Homepage/Dashboard showing quick links and critical alerts
## 4. UML Use Case Diagram:
![Iteration1 UML](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/104157021/f3356cc2-ff2a-4fa9-a586-9dd2f446867a)

## 5. UI Sketches:
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/f3bd764b-2a84-462d-86c3-918400251213" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/539b8bee-a9fa-4097-aa55-9afd19c1c8c8" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/7f30be02-8221-4c3b-afa3-ed5edcd3faf8" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/0c1cf75b-2458-41e6-b45e-471a8101d427" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/c1d27d98-31ee-4554-a084-4770a5912001" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/14316950-ebab-47be-ba83-9f51c5c2c9f3" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/6e547236-f6f0-4d20-88b1-29af6a175388" height = "400">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/ce9be270-9873-4aa6-9e30-a51921f0dff2" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e418e022-c1be-450d-9de8-1ae249358b3b" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/3c0ddba1-226e-49e8-9dc7-d46880ce294c" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/f624f70e-9ad2-411b-920e-5dca4a45fc53" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/9924556a-b2ee-48df-a7d6-67e9645d58e1" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/7447d5ff-45bf-4716-adf3-9602235792bd" width = "300">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/5c8c934f-3d51-4554-bd11-7bcb94baf2e1" width = "300">

## 6. Key use-cases:
* View notifications: including patient messages, critical alerts, and non critical alerts (notifications). Critical alerts would be those requiring immediate attention, such as phone call and possible ambulance via geolocation. The messages on this platform are not meant to serve as an instant messaging client, but rather as a way for patients to submit questions to healthcare professionals, or to request assistance.
* Patient Search, with search by name, DOB, Patient ID number, and phone number. This will display a list of all matches for the search criteria, as well as a general status of the patient determined via their health data collection (Critical, At Risk, Good, Great). The name on the search result page will also serve as a link to the patient's profile.
* Patient Profile View: each patients page will show information about them (age, sex, etc), contact info (phone, email, address), their health status (Critical, At Risk, Good, Great), as well as most recent collected health data. There will also be an option to link out to the provider's EHS for the patient account on there.
* User (nurse/doctor/employee) account view: this can be locked from editing by admin only, or allow for user to make minor changes to their account
* Homepage/Dashboard showing quick links and critical alerts: quick links will show links to the same links as the hamburger menu, and the critical alerts pane will show a condensed version of the critical alert page
## 7. Architecture:
### Packages:
- HTML, CSS, JavaScript (frontend)
- Objective C/Swift (frontend)
- Python or C++ (backend)
- SQL (backend)
### Frameworks: 
- Apple HealthKit
### Components: 
- Apple Watch
- iPhone
- Web browser (mobile or desktop)
