# 1. Introduction
### i. Purpose of the system
### ii. Design goals
### iii. Definitions, acronyms, and abbreviations
### iv. References
### v. Overview
# 3. Proposed software architecture
### i. Overview
![UMLPackage2 drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/b44fc839-c847-428a-a81c-4b721356b3e8)

### ii. Subsystem decomposition
A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.

### iii. Hardware/software mapping
A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
### iv. Persistent data management
![Untitled Diagram drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/104157021/18f0ecbb-ba13-498a-a373-4d4acc38ba31)
### v. Access control and security
![RWE2 drawio](https://github.com/joshschwing/Shannon_Project_Bucaneers/assets/144281143/46baa958-0bbf-4bfd-9530-d5169edf83d2)

### vi. Global software control
Describe how the global software control is implemented. In particular, this section should describe how requests are initiated and how subsystems synchronize. This section should list and address synchronization and concurrency issues.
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
UML Class Diagram for each subsystem in 3.ii
# Glossary
# Appendix. Project Plan

# Project tasks (product backlog) and time needed to implement with a deadline.
# Reference.

[SDD explanations](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html).