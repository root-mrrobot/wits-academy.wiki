The below class diagrams is representation of our database thus far. We have opted to use firebase and this there are no actual tables. However the setup of our data storage system can be represented as the diagram below. Users are represented by their emails and full names. Their password are stored as well to allow for validation. Courses are represented by their name and have attributes such as the category they belong to, a description of the course, and a URL of the image upload made by a teacher to represent said course.
A link that lies between the tables are fullName in Users and lecName in Courses. This is used to allow us to identify which user has created which course.

![Class Diagram drawio](https://user-images.githubusercontent.com/93796656/167357326-cd69ec72-6fba-471a-8f8b-a71d3e085b91.png)

