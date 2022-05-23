In order to use the application a user must be logged in. The user has the choice go logging in on the first page or clicking the registration button which will take them to a registration page.

On the login page the user may enter their details, if these are valid the user will be redirected to the home page. Alternatively the user may click the "forgot password button" which will bring them to the forgot password pop-up. Here they will be prompted to enter their email address.If a user with that email address exist then they will be sent an email with a link allowing them to reset their password(the link sent also contains an authentication token). After entering a new password the user will be redirected to the login page and will also receive an email notifying them of the change.

On the registration page the user can enter their details and click the register button. If anything goes wrong with the registration, for example if the users username has already been taken, then the user will be notified of this. If the registration is successful the user will be redirected to the login page.

![SequenceDiagram drawio](https://user-images.githubusercontent.com/93796656/167396296-2a784341-32d3-4634-8c82-6ed0c639e2cb.png)

Once a user clicks on either teacher or student view, they will be redirected to that page. In the student view, here they will be able to access data uploaded by teachers on specific courses as well as subscribe to said courses. In the teacher view, users will be able to create courses and upload data.  The data will then be stored in the database. If all goes well the user will be notified that the upload was successful.

## Student View

![SequenceDiagramStudentView drawio](https://user-images.githubusercontent.com/93796656/169816888-99e456fc-22a5-4cfe-83b3-c5c04bdd6918.png)

## Teacher View

![SequenceDiagramTeacherView drawio](https://user-images.githubusercontent.com/93796656/169818088-42177d4d-b955-4db0-babd-865b7024dec1.png)


