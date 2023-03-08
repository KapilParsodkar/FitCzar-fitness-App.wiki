# FitCzar Wiki


## Solution Overview

FitCzar is a Web application for assisting users as they pursue customized health and fitness goals.  It will track progress, make recommendations, accept user choices and updates, and optionally connect users with resources to support their health and fitness journey.

Purpose:
The purpose of this app is to provide users with a comprehensive and convenient platform for tracking their fitness progress and goals. Whether you're a seasoned fitness enthusiast or just starting out, the app is designed to help you reach your fitness goals and stay on track.

It will be available free of charge but will have a paid version that provides additional support and resources.


Features:
Track your daily activity, including steps taken, calories burned, and distance traveled

Set and track fitness goals, including weight loss, muscle building, and endurance training

Access a library of exercises, with detailed instructions and animations to ensure proper form

Connect with friends and share your progress and motivate each other to reach your goals

Personalized meal plans and nutrition tracking, with a database of foods and their calorie content

Get insights and analysis on your progress, with graphs and charts to help you understand your fitness journey


Technical Requirements:

The Fitness App requires a smartphone or tablet with iOS 12.0 or higher, or Android 5.0 or higher

The app requires an active internet connection for full functionality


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

Below are the Context, Container, and Component portions of the C4 architectural model for FitCzar.

### Context

[[https://github.com/kapilparsodkar/FitCzar-fitness-App/blob/main/Context.png]]

### Container

[[https://github.com/kapilparsodkar/FitCzar-fitness-App/blob/main/Container.png]]

### Component

[in progress]


## Non-Functional Requirements

FitCzar will be offered free of charge to any user who creates an account.  For these users, it will be supported by advertisements.  For a small monthly subscription fee, paid users will instead have access to support services, including coaching and live consultations.

At launch, FitCzar will focus on a modest set of the most popular fitness activities:  weight loss, and common types of exercises.  Additional regimens will be added as the service grows.

The Transport Layer Security (TLS) protocol will protect the privacy of user links to the service.  The privacy of stored user data will be protected by encryption provided by the hosting services.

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

A microservices architecture for FitCzar would involve breaking down the application into smaller, independent services that can each be developed, deployed, and maintained independently. Each service would be responsible for a specific business capability and would communicate with other services through APIs.

FitCzar app could be divided into below microservices:

User Service: This service would handle user authentication, registration, and profile management. It would store user information in MongoDB.

Exercise Service: This service would manage all data related to exercises such as types of exercises, descriptions, and calories burned.

Workout Service: This service would manage information related to user workouts such as dates, exercises performed, and the sets and reps of each exercise.

Goal Service: This service would manage the user's fitness goals and track their progress towards those goals.

Recommendation Service: This service would provide personalized exercise recommendations based on the user's fitness level, goals, and workout history.

Each of these services would be deployed and managed independently and would communicate with each other through APIs, allowing for greater scalability, flexibility, and resilience. The use of Node.js, JavaScript, and MongoDB would provide a fast and efficient development environment for the microservices architecture.

End-of-Sprint-1 Project Status Update

# Project {FitCzar} Status Update
## {END} of Sprint 1
## Date:  2023-02-15 - 2023-02-28
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| User Story-1: Initial App Set up Backend -- Arun Rao Nayineni | ✅ | 100%  |
| User Story-2: Create endpoints for '/register' and '/login' - Backend -- Arun Rao Nayineni |  🔶 | 50%  |
| User Story-3: Create mock screens for '/register' and '/login' - UI/UX -- Kapil/Alan | 🔶 | 50%  |
| User Story-4: Upskilling on React Js - UI -- Alan |✅ | 100%  |
|:--|:--|:-- |


## Current Project Status Summary:   GREEN / AMBER / RED

The project is in its initial phase. The initial App has been set up and the basic features('/register' and '/login') have been completed for the backend.

## Team Status Summary:
The team will continue with the development of the mock-up screens.

## Team Goals for the upcoming week: 
- Work on '/register' and '/login' features for the front end.



## Individual Team Member Status:

* **Arun Rao Nayineni**: Working on '/register' and '/login' for backend
    
  **Next week:** Work on user profile authentication for backend.

* **Alan**: Upskilling on React Js.

  **Next week:** Create frontend for '/register' and '/login'.

* **Kapil Parsodkar**: Working on creating mock screens for '/register' and '/login'.

  **Next week:**  Continue Working on creating mock screens.

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (ALL) 02/22/2023

## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments

# Project {FitCzar} Status Update
## {MID} of Sprint 2
## Date:  2023-03-01 - 2023-03-07
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| User Story-1: Create endpoints for '/register' and '/login' - Backend -- Arun Rao Nayineni | ✅ | 100%  |
| User Story-2: Create mock screens for '/register' and '/login' - UI/UX -- Kapil/Alan | 🔶 | 80%  |
| User Story-3: Create endpoints for '/register' and '/login' - UI/UX -- Kapil/Alan | 🔶 | 60%  |
| User Story-1: Create endpoints for '/workouts' (workouts feature)  - Backend -- Arun Rao Nayineni | 🔶 | 55%  |
| ... | ✅ | 100% |


## Current Project Status Summary:   GREEN / AMBER / RED

The project is in its initial phase. The initial App has been set up and the basic features('/register' and '/login') have been completed for the backend.

## Team Status Summary:
The team will continue with the development of the mock-up screens and parallelly work on the front end.

## Team Goals for the upcoming week: 
- Integration of '/register' and '/login' features on the front end.



## Individual Team Member Status:

* **Arun Rao Nayineni**: Working on the user profile Authentication
    
  **Next week:** Work on the workouts feature for the backend.

* **Alan**: Upskilling on React Js and working on creating mock screens.

  **Next week:** Create frontend for '/register' and '/login'.

* **Kapil Parsodkar**: Working on creating mock screens for '/register' and '/login'.

  **Next week:**  Continue Working on creating mock screens for features user profiles and workouts.

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (ALL) 03/04/2023


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments