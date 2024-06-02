### Architecture and Design



# Architecture diagram:

![architecture Diagram](https://github.com/mahmoudfiron/special-education-jerusalem/assets/119084999/8b417822-4558-4f6e-a605-8a4dec97bb56)


### front-end:
User Interface: The interface where guides and teachers interact with the website. Built using HTML, CSS, JavaScript.

Accessibility Feature: Ensures the website is accessible to users with disabilities

### Back-end: 
Web Server: Handles HTTP requests and serves static content.

Application Logic: Contains the business logic of the application, developed using frameworks like Python, Node.js, or PHP.

Content Management System: A system that allows guides to manage educational materials.

### data base layer:
User Database: Stores user information and authentication details, using databases like MySQL.

Content Database: Stores educational materials, comments, likes, and ratings, using NOSQL

# Layers Diagram:


![Screenshot 2024-06-02 214002](https://github.com/mahmoudfiron/special-education-jerusalem/assets/119084999/78e28050-9f3a-4d7d-bea0-b2a9103920ff)

1. Client Layer:
Guides: Users who upload and manage educational content.
Teachers: Users who access and interact with the educational content.

2. Access Layer:
Web Browsers: Google Chrome, Microsoft Edge
Service Interface: RESTful APIs that allow communication between the client and the server

3. Service Layer:
Content Management Service: Handles uploading, editing, and organizing educational materials.
User Interaction Service: Manages likes, comments, and ratings.

4. Database Server Layer:
MYSQL: (for structured data like user profiles, content metadata)
NoSQL Database: (for unstructured data like comments, ratings)

5. Data Input Layer:
Ratings: Users can rate educational materials.
Likes: Users can like content.
Comments: Users can comment on educational materials. 
upload:users can upload content


# Database ERD desgin:

![DataBase ERD](https://github.com/mahmoudfiron/special-education-jerusalem/assets/119084999/48908e4f-a9cc-4878-864c-8f920172337b)



# Class Diagram:


![ClassDiagram](https://github.com/mahmoudfiron/special-education-jerusalem/assets/119084999/c3b9c31e-60a2-4ff7-9978-63dd36138a1e)







