Welcome to the Software-devOps wiki!
dev: Joseph Mattouk

# Introduction

- This upgrade is being developed to develop new features and to deploy, we also want to continue the development of the bank account management system. 

- Currently the only features that exists are, posting accounts and  searching for accounts by id, and to be able to delete an account.

-  I am projecting to add a home page when the user enters the root URL of the current website, I am also going to add a feature where users can add a new field which is the country into bank accounts.

# Constraints

- Lack of knowledge in flask to be able to develop the back end
- Secure website since it is a bank that has confidential data
- Performance and run time
- Very poor designed diagram about the current status of the application to refer to

# General System Description

## System

- This software is totally self-contained software, I am building on previous code to enhance and add new features to the software. 

## System Architecture design

- The IE Bank website is the front end part of the software and is being written in javascript, specifically in vue.js the javascript framework. 
- The IE Bank API is using flask for to make http requests from the database and to push it to the front end.
- The IE Bank Database is PostegreSQL, it is in SQL because it is a relational database, it is also an open source database.

## Release strategy & environments design

- The release goal is to add new features to the software and to make a home page for the website. 
- I am not changing the data-flow just adding new features onto it. 
- Github is the environment being used to share code between the team. 

# Functional requirements

- The user should be able to look up accounts by id
- The user should be able to delete an account by id 
- The user must be able to add accounts, with the data that comes with it such as name and country
- System generates a unique account ID.

# Interface requirements

Home screen:

- User friendly home screen for easy access to key functions

Create Bank Account:

- Name and country input for account creation.

User Interface: 

- Intuitive design with clear labels and buttons

# Non-functional requirements

## System maintenance and support

- The software will be scalable and should accommodate a growing number of account without a significant drop in performance.
- The software will have an uptime almost 100% of the time and will automatically backup the data to prevent data loss.
- The website will be compatible and will be able to run on multiple web browsers.
- Error handling will be effective  by handling errors and logging mechanisms, they will be put in place to aid in issue resolution and debugging.


