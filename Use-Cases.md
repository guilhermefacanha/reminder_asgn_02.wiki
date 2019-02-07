**# Use Cases**

**Iteration 1:**

**Use case Register**

**Primary actor:** 
Student/User

**The goal in context:** 
The student/user is able to register in the reminder application 

**Preconditions:**
The architecture of the system must be available such as basic interfaces, database.

**Scenario:** 
1) the student/user accesses the reminder application on the internet.
2) the student/user enters his first name, last name, email, password and confirm password and clicks the register button.
3) the application requires the first name, last name, email, and password to be filled 
   if any of the fields are not filled the application displays an error message.
4) The application validate the email address into the database
   if the email address already exists the application displays an error message.
5) the application validates the password policy
   (it requires eight characters in length, and at least one number). 
   if the password does not follow the policy the application displays an error message.
6) the application validates password and confirm password
   if they do not match the application displays an error message.
7) The application automatically adds the user-type during the registration process.
8) the application complete the registration process after doing all the validations 
  and then allows the Student logs onto the application. 

**Priority:** High, it is a primary function of the application

**Channel to actor:** Browser and internet connection

**When available**: First Sprint

**Prototype:** 
![Login Screen](https://github.com/guilhermefacanha/reminder_asgn_02/blob/iteration1/Docs/Login%20Screen.png)

----------------------------------------------------------------------------------------

**Use case Authenticate/Login**

**Primary actor:** 
Student/User

**The goal in context:** 
The student/user is able to logs onto the reminder application 

**Preconditions:**
The register component must be available. 

**Scenario:**
1) the student/user enters his email and password and clicks the login button.
2) the application requires email and password to be filled 
   if any of the fields are not filled the application displays an error message.
3) The application validates the email address into the database 
   if the email does not exists the application displays an error message.
4) the application validates the password into the database 
   if the password does not match the application displays an error message.
5) the application complete the authentication process after doing all the validations 
  and then allows the Student enters into the application.

**Priority:** High, it is a primary function of the application

**Channel to actor:** Browser and internet connection

**When available:** First Sprint

**Prototype:** 
![Register Screen](https://github.com/guilhermefacanha/reminder_asgn_02/blob/iteration1/Docs/Register%20Screen.png)

PS.: The graphical representation of the use cases are stored in https://github.com/guilhermefacanha/reminder_asgn_02/blob/iteration1/Docs 