# Koala Learning Platform

## Background

I developed this web application as part of my second-year coursework at Coventry University.

The aim was to create a learning platform where students could access learning materials, educators could manage module content, and administrators could manage users.

The project helped me develop my understanding of web development, databases and application security.

## Technologies used

- Python
- HTML and CSS
- Bootstrap
- Jinja2
- SQLite
- SQLModel
- Git and GitHub

## Main features

- User registration and login
- Student, educator and administrator accounts
- User management
- Module listing and individual module pages
- Student enrolment
- Educator assignment
- Learning materials
- Module discussions and replies
- Responsive user interface

## Security features

### Authentication

I implemented user registration and login functionality, including password hashing and login cookies.

Passwords were hashed rather than stored as plain text.

### Access control

The application uses three different user roles:

- Students
- Educators
- Administrators

I implemented role-based checks to restrict access to certain application features.

For example, administrators can manage users, while educators have permissions to manage relevant learning materials.

### Database

I used SQLite with SQLModel to store application data, including user accounts, modules, enrolments, learning materials and discussions.

## Testing

I used automated tests to check the application during development.

My last completed test run resulted in 20 passing tests.

## Documentation

As part of the original project, I prepared documentation covering application setup, the database structure and the use and verification of AI assistance during development.

## What I learned

This project helped me understand the difference between authentication and authorisation.

I also gained practical experience in password hashing, user permissions, database management and software testing.

It showed me why security needs to be considered during application development rather than added afterwards.

## Future improvements

If I continue developing this application, I would like to explore:

- Multi-factor authentication
- Login rate limiting
- Security logging
- OWASP Top 10 security testing
- Additional access control tests

## Note

This repository contains an overview of my academic project. The original source code is held in my university GitHub repository and is not included here.
