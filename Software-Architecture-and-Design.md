# Introduction 

Following are the high level architectural descriptions including the Logical view, Development view, Process view, Physical View, and Use case diagrams for the user authentication system within the Wits Academy application, developed by team CtrlAltElite.

# Logical View

As a user opens the application the user will be taken to the login page. If the user has not previously created an account then he/she may proceed to submit valid registration credentials in order to create a new account and sign in. If the user already has an existing account, they may sign in by entering authenticated login credentials for an existing account. Invalid or unauthenticated credentials will not permit access to any user’s account details until the user has been authenticated.

![StateDiagram drawio](https://user-images.githubusercontent.com/93796656/162641413-c6ca0bbd-cef4-4974-9064-61311600e27e.png)

# Development View

The following component diagram is used to show the relationships between the different components within the system. The User application provides an interface for the client browser, the user application receives user data from the user database.

![ComponentDiagram](https://user-images.githubusercontent.com/93796656/162712009-90d975de-92f4-4df4-b39d-42d7d0cc2ee2.png)

# Process View

Once a user opens the web applications he/she will be moved to the login page, if the user enters valid existing user credentials he/she will enter the home page. Otherwise, if the user would like to register to the application, he/she can enter valid registration credentials to create a new account and once the user is created in the database, he/she will be signed in and moved to the home page.

![ActivityDiagram drawio](https://user-images.githubusercontent.com/93796656/162715391-6321bf30-b936-4be3-9b5b-ea9a5565e21c.png)

# Physical View

The Wits Academy App is deployed on an android device where the android versions are from Android 6.0 and up.

![DeploymentDiagram drawio](https://user-images.githubusercontent.com/93796656/162723107-cfdc97a4-1123-4def-8614-47ba39c7c277.png)

# Use Case Diagrams

## Login Page

![Login](https://user-images.githubusercontent.com/93796656/162641911-197c07f3-13b7-40e6-9db0-0b8150baec99.png)

## Registration Page

![Registration](https://user-images.githubusercontent.com/93796656/162641916-3c88cda0-b785-49c5-a19d-697d89e4a64f.png)

## Homepage

![HomePage](https://user-images.githubusercontent.com/93796656/162641924-61453666-72dd-4a6a-90dc-d5c54c20e7bb.png)

