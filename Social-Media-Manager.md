Introduction

1.1 Purpose
The Social Media Manager is a web based social media management platform that allows the user to access their social media accounts with ease.

1.2 Scope
The Social Media Manager is an application for all users and businesses who need to manage their social media accounts more efficiently. Users will create an account, and be able to view and change their social media accounts without trouble. Users will also be able to post to all accounts, or just to post to selected ones.

1.3 Overview
This wiki is intended to cover the key aspects of this project's scope. Sections are broken down to better explain design, functionality, and software development tools used to build Social Media Manager application. This wiki is intended for developers to break down priority features of this project.



Description
2.1 Components
There are four main components of the Social Media Manager: the front-end, server, data, and the different social media apis.

2.1.1 Front-end
The front-end, will utilize HTML5, CSS3, Javascript, and React to present the main social media components in an easily accessible way. 

2.1.2 The Server
The server is the in-between from the front-end and the database. The MySQL database is connected to the server and will provide information to the server which will then be shown for the user to see. The Flask framework will assist in the development of routing.

 2.1.3 The Database
The database will be MySQL and information will be requested from the database by Flask MySQL functions to request user data and posts. 
Naji: This might be a lot of database storage taken up as far as posts are concerned. May have to trim them after a certain time period. 


API SHIT HERE


Requirements
3.1 Functional Requirements

3.1.1 Functional Req. 1
ID: FR1
Title: User Registration
Description: If a user intends to use the Social Media Management website / application, the user must register their information, which includes username, password, email address. 

3.1.2 Functional Req. 2
ID: FR2
Title: User Login
Description: If they have already registered on the website, the user logs in by providing their email and password.
Dependencies: FR1

3.1.3 Functional Req. 3
ID: FR3
Title: Reset Password
Description: If the user forgot their password, they can request a password reset. A link allowing them to do so will be sent to their registered email address.
Dependencies: FR1




3.1.4 Functional Req. 4
ID: FR4
Title: Social Media Login
Description: The user can login to different social media accounts.
Rationale: The user can see different social media stuff.
Dependencies: FR2

3.1.5 Functional Req. 5
ID: FR5
Title: Dynamic Tab
Description: The user can access different social media through dynamically created tabs. There should be a maximum number of tabs that can be created which depends on page layout. 
Rationale: This will make it easy for the user to access whatever content they want to see. It has to be dynamic because, if they add another account it would have to show.
Dependencies: FR2, FR4

3.1.6 Functional Req. 6
ID: FR6
Title: Post to Accounts
Description: The user can choose to post to one social media account, a few social media accounts, or all of them.
Dependencies: FR2, FR4, FR5

3.1.7 Functional Req. 7
ID: FR7
Title:
Description:


3.2 Tools and Languages
HTML5 + CSS3
Javascript
React
MySQL
Flask
Python
