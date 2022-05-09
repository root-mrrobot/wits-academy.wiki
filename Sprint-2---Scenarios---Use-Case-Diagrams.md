***

|Use Case Name   |Registration|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to create an account on the platform|
|Preconditions   |-The user must have access to an internet connection <br />-The user must have access to the platform|
|Postconditions  |-The user's details will be stores in the database <br /> -The user will be able to login with these credentials.| 

**Brief Description**

The user is prompted to create an account on the platform. They enter their details, it gets validated and the registration is successful

**Basic Flow:**

User enters details into registration fields
The system validates and verifies the details and stores details in a database
The system creates an account for the user
The user is able to login with these credentials

**Exceptions:**

The user enters invalid information

The user already has an account

The system is offline

**Use Case Diagram:** 
  
![Registration](https://user-images.githubusercontent.com/93796656/167353768-fe9bb79b-8a98-460b-9cfc-dcba146f325c.png)
          
***

|Use Case Name   |Login|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to log into platform|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform|
|Postconditions  |-The user's will be redirected to the home landing page <br /> -The user will be able to use the platforms services|

**Brief Description**

The user is prompted to enter their login credentials on the platform. They enter their details, it gets validated and the login is successful

**Basic Flow**

User enters details into login fields
The system validates and verifies the credentials against that in a database
The user is redirected to the home landing page

**Exceptions:**

The user enters invalid credentials
The system is offline

**Use Case Diagram:**

![Login](https://user-images.githubusercontent.com/93796656/167354037-4800298d-8e0f-4a4f-a7b0-9f222cb13874.png)

***

|Use Case Name   |Landing Home Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to either the teacher or student view <br /> -The user will be able to use the platforms services in either view|

**Brief Description**

The user is prompted to between proceeding as a teacher or a student. The decide upon which to proceed as and press the corresponding button, it gets validated and the user is successfully redirected to the homepage of either view.

**Basic Flow**

User presses the button of which they choose to proceed as (teacher or student)
The system validates the clicked button
The user is redirected to the homepage of the view that they have selected

**Exceptions:**

The user does not choose to proceed as either.

The system is offline

**Use Case Diagram:**

![LandingHomePage](https://user-images.githubusercontent.com/93796656/167355785-4a6bac78-7edc-4765-9289-799c29b56916.png)

***

|Use Case Name   |Student View|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to act as a student and have access to services available to students|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in <br /> -The user must be in student view|
|Postconditions  |-The user's will have access to student view <br /> -The user will be able to use the platforms services in student view|

**Brief Description**

The user has chosen to be a student in student view in this instance. There is a lot of functionality available in the student view. Using the navigation bar you can either be on the homepage viewing all courses, the subscriptions page viewing your subscriptions to the account page viewing your account and being able to change to teacher view. When any button is pressed it gets validated and the user is the successfully redirected to the subsequent page.

**Basic Flow**

User presses the navigation button of which fragment they wish to view
The system validates the clicked button
The user is redirected to the correct fragment that they have selected and the user now has access to all functionality of said fragment.

**Exceptions:**

The system is offline

User is in teacher view

**Use Case Diagram:**

![StudentView drawio](https://user-images.githubusercontent.com/93796656/167379224-9509fb2a-2844-4288-87f1-8fc8e9f388f9.png)

***

|Use Case Name   |Teacher View|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to act as a teacher and have access to services available to teachers|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in <br /> -The user must be in teacher view|
|Postconditions  |-The user's will have access to teacher view <br /> -The user will be able to use the platforms services in teacher view|

**Brief Description**

The user has chosen to be a teacher in teacher view in this instance. There is a lot of functionality available in the teacher view. Using the navigation bar you can either be on the homepage adding a course as a teacher, the courses page viewing the courses you have created to the account page viewing your account and being able to change to student view. When any button is pressed it gets validated and the user is the successfully redirected to the subsequent page.

**Basic Flow**

User presses the navigation button of which fragment they wish to view
The system validates the clicked button
The user is redirected to the correct fragment that they have selected and the user now has access to all functionality of said fragment.

**Exceptions:**

The system is offline

User is in student view

**Use Case Diagram:**

![TeacherView drawio](https://user-images.githubusercontent.com/93796656/167381244-a347e500-044f-42d1-a9c9-d924c6a51ee3.png)

***
