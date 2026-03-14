# Express Posts CRUD App

A simple CRUD (Create, Read, Update, Delete) web application built using **Node.js, Express, and EJS**.

This project demonstrates how RESTful routes work in Express and how server-side rendering is done using EJS templates.

## Features

* Create a new post
* View all posts
* Edit existing posts
* Delete posts
* Unique IDs generated using UUID
* Method override used for PATCH and DELETE requests

## Tech Stack

* Node.js
* Express.js
* EJS
* UUID
* Method-Override
* HTML / CSS

## Project Structure

rest_class
│
├── public/        → static files (CSS, images)
├── views/         → EJS templates
├── index.js       → main server file
├── package.json   → dependencies
└── README.md

## Installation

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/express-posts-crud.git

2. Go to the project folder

cd express-posts-crud

3. Install dependencies

npm install

4. Start the server

node index.js

## Usage

Open your browser and go to:

http://localhost:9090/posts

## Learning Purpose

This project was built to practice:

* RESTful routing
* Express server setup
* CRUD operations
* EJS templating
* Method override middleware