# Smart Internship Management System (DTI412)

A Django web application implementing a custom user model, session authentication, Role-Based Access Control (RBAC), and environment variable security.

## Features
- **Custom User Model (`CustomUser`)**: Extends `AbstractUser` with `student_id` and `faculty` fields.
- **Session Authentication**: Login, logout, and `@login_required` dashboard protection.
- **Role-Based Access Control (RBAC)**: Django Groups (`Student`, `Lecturer`, `Admin`) with `403 Forbidden` enforcement on restricted routes.
- **Environment Security**: Sensitive settings (`SECRET_KEY`, `DEBUG`) loaded via `.env` and `python-dotenv`.

## How to Run
1. Clone the repository and enter the project folder: