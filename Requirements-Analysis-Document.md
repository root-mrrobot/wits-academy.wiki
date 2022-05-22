# Purpose, Audience and Scope

Online Learning Platforms have become increasingly popular. At this moment, online learning is becoming a huge catalyser for people and companies to help the adoption of this rapid change in the world. A big challenge is upon learners as they do not know where to put their efforts. With so man online platforms and even more courses it is difficult for users to truly know what to do. We strive to solve the challenges for both students and teachers. An interactive application with extreme legibility and credibility is what the general public needs and thus it is what we will provide. Our application sets out to maximise productivity and reduce frustration and burn-out. An architectural style (or architectural pattern) is a general, reusable solution to a commonly occurring problem in software architecture within a given context.
In out given application we have a client-server architectural style.

# Overview

Since the use of Online Learning Platforms has increased drastically in the past 2 years alone, teachers and students alike commonly struggle with online learning platforms at their disposal. Here is where we come in! With our android-based application, here are a few of the high level functionalities users will have at their disposal:

* Create (teacher) and subscribe to (student) online courses 
* Upload resources to a course which are split up by topics (e.g. slides, videos, etc.) (teacher) 
* Rate and comment on a course (student)
* Run quizzes for a course as well as instantiate a marking process (teacher)
* Ask and answer questions on a forum
* Send notifications to students (teacher) 
 
# High Level Functional and Non-Functional Requirements

## Functional Requirements

Functional requirements define the basic system behaviour. Essentially, they are what the system does or must not do, and can be thought of in terms of how the system responds to inputs. Functional requirements for our application include:

### Universal-User Requirements

All users will have the ability to:

* Register a new account
* Login to their existing account if they provide authenticated login details
* Access to a landing homepage to choose between student and teacher view
* The ability to change between student and teacher view
* Upload a profile picture
* Logout

### Teacher-User Requirements

Teachers will have the ability to:

* Have a homepage with their relevant details and functionality
* Create a course with a name, description, category and an image upload
* View all courses created by user as a list
* Create topics for courses created by uses
* Upload resources (pdfs and videos) for specific course topics
* View all already uploaded resources for all course topics
* Have a singular page for each course with relevant information (from list view)
* View account page and change over to student view

### Student-User Requirements

Students will have the ability to: 

* Have a homepage with their relevant details and functionality
* Have a homepage that displays all courses available from teachers. This can be filtered by category
* When a course is clicked on in the home page, a pop-up is rendered will additional information on said course.
* Student can subscribe to courses and view all their subscriptions
* Student can view topics within a course they are subscribed to
* Student can view all resources for subscribed to courses
* Students can download all resources available to them
* View account page and change over to teacher view

### System Requirements

Since the application is android-based it will be able to used on all android devices.

## Non-Functional Requirements 

Non-functional requirements are product properties and focus on user expectations and do not affect the basic functionality of the system. Non-Functional requirements for the Online Learning Platform application include:

### Performance

User must be able to switch between pages on the APP promptly with the speed of their internet connection being the only bottleneck
Models should have a fast enough response time in order to still provide a good user experience

### Reliability/Availability

The server hosting the application should run without end(except for system maintenance) in order to make the application available at all times of the day, accommodating for all users across the world.

### Usability 

All buttons should be clearly visible in order to make functionality apparent.
Color scheme will be simple yet contrasting in order to not overwhelm the user but instead provide a visually appealing experience.

### Security

Only users with authenticated login credentials can sign in.
User passwords must be encrypted

### Scalability

The application should be scalable in order to support many users
It must be able to support many users simultaneously