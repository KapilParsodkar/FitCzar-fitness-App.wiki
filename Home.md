# FitCzar Wiki


## Solution Overview

FitCzar is a planned Web application for assisting users as they pursue customized health and fitness goals.  It will track progress, make recommendations, accept user choices and updates, and optionally connect users with resources to support their health and fitness journey.

It will be available free of charge, but will have a paid version that provides additional support and resources.

FitCzar will consist of the following three components:

### 1. Web app (FitCzar fitness app)

This application will allow each user to create and update a profile of their health and fitness data, and their personal goals.  It will convey this information to the analysis program, receive and display recommendations made by the analysis program, report user choices and updates back to the analysis program, and remind users of actions required by their chosen regimen at appropriate times.  Users will have full control over whether and when to receive these notifications.  It will also have the capability to direct users to services advertised by certified trainers, nutritionists, fitness facilities, and other health professionals.

### 2. Analysis program

This program will be the brains of FitCzar.  It will receive input from each user's Web app, analyze their data and their goals, and send back personalized recommendations for display and use by the app.  For users of the free version, it will send advertisements for health and fitness products and services that align with each user's stated goals and projected needs.  An optional paid version will instead provide a connection for users to consult with certified trainers, nutritionists, and other health and fitness professionals under contract to FitCzar.

### 3. Database

The database will store all data and recommendations for each user, updated by the analysis program.


## Technology Stack

The three components of FitCzar will run on one or more hosting services.

The **Web application** will be HTML-based, and will use JavaScript developed with Node.js for accepting and displaying information.  Kapil Parsodkar and Alan Clark will share responsibility for developing this component of the system.

The **back-end analysis program** will be developed primarily by Kapil and Arun Rao Nayineni using Node.js.

The **database** will be developed using NoSQL (Mongoose) and Node.js.

Development will follow the Scrum methodology with two-week sprints.


## Solution Design

### Context

[[https://github.com/kapilparsodkar/FitCzar-fitness-App/blob/main/Context.png]]

<architecture models go here, once we have them>


## Non-Functional Requirements

FitCzar will be offered free of charge to any user who creates an account.  For these users, it will be supported by advertisements.  For a small monthly subscription fee, paid users will instead have access to support services, including coaching and live consultations.

At launch, FitCzar will focus on a modest set of the most popular fitness activities:  weight loss, and common types of exercises.  Additional regimens will be added as the service grows.

The Transport Layer Security (TLS) protocol will protect the privacy of user links to the service.  The privacy of stored user data will be protected by encryption provided by the hosting services.

<consider things like accessibility, capacity, availability, performance, privacy, quality, scalability, testability, usability, security, etc... and how we'll address them>

FitCzar's solution should satisfy the following non-functional requirements:

Accessibility: The Web app should be accessible for users with disabilities.
Capacity: The system should be able to handle a large number of users.
Availability: The Web app should be available 24/7.
Performance: The Web app should be responsive and efficient.
Privacy: User data should be kept confidential and secure.
Quality: The Web app should have a high level of quality and be free of defects.
Testability: The system should be easy to test.
Usability: The Web app should be easy to use and intuitive.
Security: The system should be secure and prevent unauthorized access to user data.



## Assumptions
The Web app will be developed using HTML and JavaScript with Node.js.
The analysis program will be developed using Node.js.
The database will be developed using NoSQL (Mongoose) and Node.js.
The development will follow the Scrum methodology with two-week sprints.

particularly about the architecture

