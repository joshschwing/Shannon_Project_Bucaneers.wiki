# Shannon Health Project Install Guide
Our Course: We created this project as a part of our Software Engineering (CS-4306-010) course at Angelo State University. We developed this Project during the Fall 2023 section of the course, with Dr. Erdogan Dogdu as our professor.

About Our Project: We created this project to develop a system to collect Apple HealthKit data from patient devices, have that data uploaded to a Firebase database, and use this data in a web based healthcare provider portal used to look at patient health information. This includes data like heart rate, step count, and more. This software is not meant to replace a full service EHR system, but rather to serve in a smaller niche.

# Components
-	HTML
-	CSS
-	JavaScript
-	SwiftUI
-	Firebase Realtime Database (NoSQL)
-	Apple HealthKit
-	Google Firebase Authentication
-	Azia Web Template
-	Xcode
-	Apple Watch
-	iPhone
-	Web browser (mobile or desktop)


# Database Setup
Since our database is hosted through Firebase, we have the ability to import and export our database file as a JSON. Though we cannot speak on other database services, we will explain how to import our database setup from our GitHub into your own Firebase project.

### Requirements:
A web browser and computer capable of running Firebase web client, a Google Firebase account, and a JSON file to import (available on our GitHub).

### Instructions:
1.	Navigate to “Build” in the left sidebar under Product categories in your Firebase project.
2.	Select “Realtime Database”.
  
![1](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/bc0b1da6-5550-43be-973e-8ad0cc04b7f2)

3.	Select “Create Database”. Follow the prompts for the server location and security options you would like.
 
![2](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/708326ef-1fdc-4b4e-99b4-3a0ee2e1030e)

4.	Click the 3 dots in the top right of the database window, and select “Import JSON”.
 
![3](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/cd7dbf56-7fed-4863-b330-ca466934b773)

5.	Open up the file browser of your PC, and navigate to where you saved the copy of our JSON from our GitHub. 
 
![4](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/10ac3588-1411-4e6a-88e2-ce937f2360ba)

6.	Select import, confirm the overwrite of your existing (empty) database, and our database should be imported for you to use and edit as you like.
 
![5](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/4fff6c74-c50b-4912-b9d0-ab5ee8ab0141)

# Web App Setup
Due to the simplicity of running HTML, CSS, and JavaScript code, there are a few different ways you can install/run the web app for our project. The easiest option includes just running the code locally on your computer, but there are also options like hosting it yourself on a GitHub account, or hosting on Firebase since that’s already where your database will be set up. Firebase will be the steps we outline for this guide.

### Requirements:
A computer with admin access and a command line interface, a Firebase account, and a copy of the HTML, CSS, and JavaScript files you would like to host (available on our GitHub page)

### Instructions:
1.	Navigate to “Hosting” in the left sidebar under Product categories in Firebase.
 
![1](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/4d0c6b1b-40b4-403e-9780-367d191af39a)

2.	Click “get started”, and follow the instructions provided by firebase to get your hosting set up.
 
![2](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/0a80f2b9-5c72-4bf5-9a61-c7433073e7a0)

3.	Run the terminal command provided by Google to install local side Firebase tools (Command Prompt on Windows, Terminal on Mac or Linux). Please note a picture of expected terminal input and output will be included after the final step.
 
![3](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/c1d3fb6d-c35f-4813-befb-ceb34100f99b)

4.	Run the login command provided by Firebase, and follow the prompts in your terminal
5.	Now run the initialize command provided by Firebase to initialize your hosting
a.	Make sure you are navigated to the directory you want to host your web files out of before running the initialize command. By default, it will run the initialize out of your current directory.
 
![4](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/6b8020bb-8dd8-4130-b303-8989d9085a08)

6.	Firebase will create a “public” directory in the directory you initialized in. You can now drag and drop the files you want to host into this “public” directory. Ideally, these would be the HTML, CSS, and JavaScript files you download from our GitHub.
7.	Once the files you want hosted are moved, run the deploy command provided by Firebase. Your website is now hosted, and the terminal will print the URL so you or anyone can visit the site you’re hosting.
 
![5](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/89ea23ef-59f0-4511-8545-9e2728b615e1)

 
![6](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e69e623a-905c-457d-a25e-eeb9aa1adac5)


For Management and Setup of the Azia template:

How to use Shannon Webpage Dashboard?

0 - Install node-gyp package. If you don’t know installation steps, please [click here](https://github.com/nodejs/node-gyp)

1 - Click the Clone or Download button in GitHub and download as a ZIP file or you can enter the command git clone https://github.com/BootstrapDash/azia-admin.git in you terminal to get a copy of this Dashboard, sign-in, and sign-up webpages that includes bootstrap and other library files.

2 - After the files have been downloaded you will get a folder with all the required files.

3 - Open your terminal (Run as Administrator). You can install all the dependencies in the template by running the command npm install. All the required files are in the node modules. If you did not run with admin authorities, you can see errors.

4 - Find the file named index.html, check what components you need. Open the file in a text editor and you can start editing so the webpage fits the needs of the user. Comments have been added to the code to show the user possible functionalities that can be added.

5 - Now that your project has kick-started, all you need to do now is to code and make changes in order to connect the required database to the webpage.

# iOS App Setup
In a real life deployment of our application, it would be posted on the Apple app store and available for download, but since this is a proof of concept project, we are manually sideloading it.

### Requirements:
A Mac running MacOS 13.5 or later, XCode 15 or later installed, and iPhone on iOS 17 or later with developer mode enable. An apple developer account may be required to sign the app for iOS installation.

### Instructions:
1.	On our [Shannon GitHub page](https://github.com/joshschwing/Shannon_Project_Bucaneers), locate the file named “Shannon Health Sync.xcodeproj” and download it.

2.	Double click this file and it should open in XCode. You are then able to compile it, and run it in the XCode iOS simulator, or follow the next steps to compile and run it on your own device.

![1](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/97ad811f-34c9-4c7c-9d4b-6d75a005c617)

3.	Making sure your device is plugged into the Mac via USB, in the bar in the top middle of the screen, click the device name, which will default to a simulated iPhone, such as “iPhone 15 Pro”, next to the application’s title. This will generate a drop down that will show all available options. Click your device’s name.
 
![2](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/63562676-4491-4c89-97a9-a56db8d2f868)

4.	Once your device is select the “Play” button in the top left corner. This will compile the app and begin installing it to your device.
 
![3](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/afd3e9d3-6557-4f2d-8096-f0081a86928c)

5.	Your device will complain that the app is not made by a trusted developer. You will need to navigate to iOS general settings, select “VPN and Device Management”. You should see a tab that says “Apple Development: [your email used to compile and sign the app]”. Click this, trust the app.
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/8bdc9753-3075-4d0a-b8f4-9cbeb67b7ecd" width = "250">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/e3fc1180-85fc-4481-a350-44c25c73831e" width = "250">
<img src="https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144168861/71d97349-7125-4320-878b-25f2d71c5b67" width = "250">
6.	Once the app is trusted, it is fully installed, and you can now run it.