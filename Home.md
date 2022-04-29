# Project Overview

## Project Description
The goal of this project is to create a website that offers ski equipment rental services. By logging on to this site as a customer, the user can browse through the ski equipment in stock and easily rent/return them; By accessing the site as an administrator/manager, the user can check rental records and remove broken equipment in a timely manner.

## Technologies We Are Using
We are using [Slack](https://app.slack.com/client/T02UJ38921F/C035A6AKXQU) (for team communication), [GitHub](https://github.com/ITworkonline/ski_rental_heroku) (for code storage), and [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2557192) (for task management) for this project. For the back-end, we will use Python. HTML will be used for the front-end.

## System Deployment
We are deploying our system on [Heroku](https://flask-deploy-ski.herokuapp.com/).

## Design Decisions
* Framework (Flask): We considered to use Django first. Because it's a famous framework to design a full stack project. But after comparing with Flask, we choose Flask as our framework. It's a lite version of Django. Since our project won't be really complicated, Flask should be enough. 
* Database (Flask-Sqlalchemy): At the beginning of design, we want to use flask-mysql. But it seems the version of this package has no longer been updated. And there are some error when we tried to create two databases. So we decided to use Flask-Sqlalchemy as our ORM database. 

## Design Details
Here's the high architecture diagram of our project:
![diagram](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/Architecture_Diagram.png)
Together with the "low" architecture diagram:
![low diagram](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/Low_Architecture_Diagram.png)

In general, our group used two SQLAlchemy database for storing all the ski equipment and user information respectively. These databases were linked to the Flask APP (and it connects to the SMTP server for accessing permission for sending all kinds of verification emails to the user) for handling all the CRUD-related process. By connecting the Flask APP with the GitHub repo, which later pushes the code to Heroku through continuous integration, we finished delivering this project from locally runnable to accessible through an URL that can be accessed by every single person.

As you can see from the Main Functionality section listed in the "low" architecture diagram, we created two different webpages for handling the two different modes: customer mode and manager mode. The user can only process CRUD-related commands in manager mode, which was why we only connected the ski database with full accessibility to the manager mode page. The customer mode can view the database as well, but the user can only book an equipment, instead of really delete or add stuffs into it.