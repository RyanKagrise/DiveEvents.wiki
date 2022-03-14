# Dive Events

This site is a clone of EventBrite. 

Dive Events is a site designed to allow people to post dive events!

## Technologies Used

React/Redux/SQL/Sequelize/CSS/HMTL/Express/Node

## Getting Started

1. Clone this repo: git clone git@github.com:RyanKagrise/DiveEvents.git

2. Install dependencies from the root directory: npm install

3. Create a POSTGRESQL user with CREATEDB and PASSWORD in PSQL

4. Create a .env file in the backend directory based on the .env.example found within the respective directory

5. Enter your username and password information into your .env file along with your desired database name, a secured combination of characters for your JWT_SECRET, and your desired PORT (5000).

6. Add the following proxy to your package.json file within your frontend directory, replacing or keeping the 5000 port to match your PORT configuration found in your .env file: 'proxy': 'http://localhost:5000'

7. Create database, migrate, and seed models: npx dotenv sequelize db:create, npx dotenv sequelize db:migrate, npx dotenv sequelize db:seed:all

8. Start the services in the backend directory: npm start

9. Start the services in the frontend directory: npm start, which should open the project automatically. If this doesn't occur, navigate to http://localhost:3000.

10. You can use the demo user to access the site and/or create a user with the sign up functionality. 


## Features

Logged in users can performing the following actions:

- Add/View/Edit/Delete Events
- Add/View/Delete Categories
