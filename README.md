# Django Web Application – ICT712 Tutorial Exercise Part A

## 1. Project Overview

This project was developed as part of **ICT712 – Tutorial Exercise Part A**. It demonstrates the implementation of fundamental web application features using Python and the Django web framework.

The application contains five practical exercises covering session management, user authentication, protected page access, form validation, navigation and user registration.

The project was developed using Visual Studio Code and tested locally through Django's development server.

## 2. Project Objectives

The main objectives of this project are:

- Implement a session-based visit counter.
- Develop a user authentication workflow.
- Restrict access to protected pages using authentication.
- Create Django forms with built-in and custom validation.
- Implement reusable navigation using Django templates.
- Develop a user registration form with password confirmation.
- Test and validate the functionality of the application.

## 3. Technologies Used

| Technology | Version / Purpose |
|---|---|
| Python | 3.12 |
| Django | 5.2.20 |
| HTML5 | Web page structure |
| SQLite | Database |
| Visual Studio Code | Development environment |
| PowerShell | Terminal and command execution |
| Web Browser | Application testing |

## 4. Project Structure

```text
ICT712_PartA/
│
├── ict712site/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── webdemo/
│   ├── migrations/
│   │
│   ├── templates/
│   │   ├── base.html
│   │   └── webdemo/
│   │       ├── visit_counter.html
│   │       ├── login.html
│   │       ├── protected.html
│   │       ├── contact.html
│   │       └── register.html
│   │
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── venv/
│
├── db.sqlite3
├── manage.py
└── README.md
```

**Note:** The `venv` directory contains the Python virtual environment. It is not necessary to include the virtual environment itself when sharing the source code.

## 5. Application Features

### Exercise 1 – Session-Based Visit Counter

The application uses Django sessions to maintain the number of times a user visits the session demonstration page.

The visit count is retrieved from the session, incremented and stored again. The updated value is passed to the HTML template and displayed in the browser.

**Main files:**
- `webdemo/views.py`
- `webdemo/urls.py`
- `webdemo/templates/webdemo/visit_counter.html`

**URL:**
`http://127.0.0.1:8000/session-demo/`

### Exercise 2 – Authentication Workflow

The application implements authentication using Django's built-in authentication functionality.

The login view checks the submitted username and password using `authenticate()`. If the credentials are valid, the user is authenticated using `login()`. Invalid credentials produce an error message.

The logout view uses Django's `logout()` function to terminate the user's authenticated session.

**Main files:**
- `webdemo/views.py`
- `webdemo/urls.py`
- `webdemo/templates/webdemo/login.html`

**URLs:**

- Login: `http://127.0.0.1:8000/login/`
- Logout: `http://127.0.0.1:8000/logout/`

### Exercise 3 – Django Forms and Validation

A contact form was developed using Django's Forms framework.

The form contains three fields:

1. Name
2. Email
3. Message

The form implements the following validation rules:

- Name cannot exceed 50 characters.
- Email must follow a valid email format.
- Message must contain at least 10 characters.
- Message must include the word "urgent".

A custom validation method named `clean_message()` checks the message content and raises a validation error if the required word is missing.

**Main files:**
- `webdemo/forms.py`
- `webdemo/views.py`
- `webdemo/urls.py`
- `webdemo/templates/webdemo/contact.html`

**URL:**
`http://127.0.0.1:8000/contact/`

### Exercise 4 – Update Navigation

A reusable base template was created to provide a consistent layout across the application.

The base template contains the application heading, navigation menu and a content block.

Django template inheritance is used through the `{% extends 'base.html' %}` statement.

The navigation menu contains links to:

- Session Demo
- Contact Form
- Register
- Login
- Protected Page

**Main file:**
- `webdemo/templates/base.html`

### Exercise 5 – Registration Form Extension

A user registration form was developed using Django Forms.

The registration form contains:

- Username
- Password
- Confirm Password

The `clean()` method compares the password and confirmation values. If they do not match, a validation error is displayed.

The `save()` method uses Django's `User.objects.create_user()` function to create a new user account with a securely hashed password.

After successful registration:

1. The user account is created.
2. A success message is generated using Django's messages framework.
3. The user is redirected to the login page.
4. The user can log in using the newly registered credentials.

**Main files:**
- `webdemo/forms.py`
- `webdemo/views.py`
- `webdemo/urls.py`
- `webdemo/templates/webdemo/register.html`
- `webdemo/templates/webdemo/login.html`

**URL:**
`http://127.0.0.1:8000/register/`

## 6. Installation and Setup

### Prerequisites

Before running the application, ensure that the following software is installed:

- Python 3.12
- Visual Studio Code
- pip (Python package manager)

### Step 1 – Open the project directory

Open the project folder in Visual Studio Code.

### Step 2 – Create a virtual environment

```powershell
python -m venv venv
```

### Step 3 – Activate the virtual environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4 – Install Django

```powershell
python -m pip install "Django>=5.0,<6.0"
```

### Step 5 – Apply database migrations

```powershell
python manage.py migrate
```

This creates the database tables required by Django's authentication and session functionality.

### Step 6 – Start the development server

```powershell
python manage.py runserver
```

### Step 7 – Open the application

Open the following address in a web browser:

`http://127.0.0.1:8000/`

The Django application will be available locally.

## 7. Creating an Administrator Account

To create a Django superuser account, execute:

```powershell
python manage.py createsuperuser
```

Follow the terminal instructions to enter the username, email address and password.

The Django administration panel can be accessed at:

`http://127.0.0.1:8000/admin/`

## 8. Application URLs

| Feature | URL |
|---|---|
| Session Demo | `/session-demo/` |
| Contact Form | `/contact/` |
| Register | `/register/` |
| Login | `/login/` |
| Logout | `/logout/` |
| Protected Page | `/protected/` |
| Django Admin | `/admin/` |

## 9. Testing and Validation

The application was tested using the local Django development server.

The following tests were performed:

| Test | Expected Result | Outcome |
|---|---|---|
| Open session demo | Visit count displayed | Passed |
| Refresh session page | Visit count increases | Passed |
| Login with valid credentials | User authenticated | Passed |
| Login with invalid credentials | Error message displayed | Tested |
| Logout | User session terminated | Passed |
| Access protected page while logged out | Redirect to login | Tested |
| Access protected page while logged in | Protected content displayed | Passed |
| Submit valid contact form | Confirmation displayed | Passed |
| Submit invalid contact message | Validation error displayed | Passed |
| Register with matching passwords | Account created | Passed |
| Register with different passwords | Validation error displayed | Passed |
| Login with newly registered account | Authentication successful | Passed |

## 10. Security and Validation

The application uses Django's built-in security and validation functionality.

Important features include:

- Passwords are stored using Django's password hashing mechanism.
- CSRF tokens are included in POST forms.
- Django authentication functions manage login and logout.
- The `login_required` decorator restricts access to the protected page.
- Django form validation checks submitted data.
- Password confirmation prevents registration when the two password values differ.

## 11. Database

The project uses SQLite, which is Django's default database configuration.

The database file is:

`db.sqlite3`

Django uses this database to store user accounts and other application-related information.

Database migrations are managed through Django's migration system.

## 12. Troubleshooting

### Django command not recognised

Activate the virtual environment and use:

```powershell
python manage.py runserver
```

### TemplateDoesNotExist error

Check that the HTML templates are stored in the correct directory:

```text
webdemo/templates/
```

The base template must be located at:

```text
webdemo/templates/base.html
```

### Page not found (404)

Check the URL patterns in:

- `ict712site/urls.py`
- `webdemo/urls.py`

Ensure that the required route is configured correctly.

### Database or migration errors

Run:

```powershell
python manage.py makemigrations
python manage.py migrate
```

Only run `makemigrations` when model changes require new migrations.

### Port already in use

Start the development server using another port:

```powershell
python manage.py runserver 8001
```

Then access:

`http://127.0.0.1:8001/`

## 13. AI Use Disclosure

ChatGPT was used as a learning and development assistance tool during this project.

The assistance included:

- Explaining Django concepts.
- Understanding project configuration.
- Debugging implementation issues.
- Explaining authentication and session management.
- Supporting form validation and registration implementation.
- Reviewing code and explaining its functionality.

The suggested implementations were reviewed and tested in the local Django environment. The student remains responsible for understanding and validating all submitted work.

## 14. Conclusion

This project demonstrates the development of a basic web application using Python and Django.

The five exercises provided practical experience with session management, authentication, protected page access, form validation, reusable templates and user registration.

The application was tested locally to verify its main functionality. The project provides a foundation for understanding Django's structure and the development of functional web applications.

---

**Project:** ICT712 Tutorial Exercise Part A  
**Framework:** Django  
**Language:** Python  
**Database:** SQLite  
**Development Environment:** Visual Studio Code  
**Status:** Practical implementation and testing completed.