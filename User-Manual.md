# Web App User Manual
To use our Web app healthcare provider side service, first make sure it is properly hosted, as outlined in our installation guide. 

Upon visiting the site, ensure you have proper access as granted by your supervisors and IT department. If this is your first time using the portal, please set up your account, if not, log in to arrive at the dashboard page.

On your dashboard, you will have access to lots of useful information. You can see charts based off of collected stats, and also lists of patients, and patients who may at risk. You also have a shortcut to patient search, return to dashboard, and out to MyChart/HER. The top right of the screen also has a notification shortcut, and my profile shortcut.

To view notifications/alerts, click the bell button in the top right, and you may interact with the matter needing attention

To return to your dashboard at any time, click the dashboard button in the top middle.

To return back to Epic/your EHR, click the MyChart button next to dashboard in the top middle.

To view your profile, edit account settings, or log out, click your profile picture in the top right to access the account menu.

To search a patient, click the search patient button, type their name, and you will be taken to the patient you’ve searched.

When viewing a patient’s profile, you may also download their results in a printer friendly file, for use elsewhere.

# iOS App User Manual
To use our iOS patient side app, first make sure it is properly compiled, signed, installed, and trusted on your device as outlined in our Installation guide. 

The main function served by our iPhone app is that it is meant to log in a patient, and upload their health data to the database for processing and use by healthcare professionals. It is not meant to have a complex UI or difficult user experience for the patient, and they should not be expected to interact with it often, as it should act mainly as a background task uploading their health data. The app works independent of the user’s Apple Watch, and can actually be used without one entirely, uploading just data the iPhone alone captures, though this is not recommended due to the iPhone recorded stats being less reliable than stats recorded by the watch.

Upon launching the app for the first time, you will be prompted to log into your Shannon Health Sync account. Please type in the email and password for your account, and select “login”.

Once the app begins running its post login functions, it will prompt you for a few HealthKit Privacy permissions. There must be granted in order for the app to function properly. 

When the app is running for the user, it will confirm that data is being properly uploaded to the database. To properly function, it should be left running in the background so that it can continuously upload data as it is recorded. 

Once running, the app requires little action from the patient, other than being relaunched after the phone is rebooted.

# Firebase Backend User Manual
Though most necessary functions are available from the end user GUIs, some actions must be performed from the backend by a Firebase console admin. In a more fleshed out, real life implementation of this, these functions would be integrated into an elevated user management portal, but due to time constraints, we left these as backend options only. 

Functions for add user, reset password, disable user, and delete user are all available from the console GUI for Firebase authentication. These can all be accessed by navigating to your instance of the project in Firebase, clicking Authentication, and making the changes necessary.
