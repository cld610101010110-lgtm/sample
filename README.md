# Django Todo App

A simple and elegant todo list application built with Django, featuring user authentication and a clean, modern interface.

## Features

- User registration and authentication
- Create, view, complete, and delete todos
- Each user has their own private todo list
- Clean and responsive UI
- SQLite database (easy to set up and run)

## Requirements

- Python 3.8 or higher
- pip (Python package installer)

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run Migrations

```bash
python manage.py migrate
```

### 3. Create a Superuser (Optional)

To access the Django admin panel:

```bash
python manage.py createsuperuser
```

Follow the prompts to create your admin account.

### 4. Run the Development Server

```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## Usage

1. **Register**: Navigate to `http://127.0.0.1:8000/register/` to create a new account
2. **Login**: Go to `http://127.0.0.1:8000/login/` to log in
3. **Manage Todos**: After logging in, you'll be redirected to your todo list where you can:
   - Create new todos
   - Mark todos as complete/incomplete
   - Delete todos
4. **Admin Panel**: Access the admin panel at `http://127.0.0.1:8000/admin/` (requires superuser)

## Project Structure

```
todoproject/
├── manage.py
├── requirements.txt
├── README.md
├── todoproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── todoapp/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── views.py
    ├── urls.py
    ├── migrations/
    └── templates/
        └── todoapp/
            ├── base.html
            ├── login.html
            ├── register.html
            ├── todo_list.html
            └── todo_create.html
```

## Features in Detail

### Authentication
- Secure user registration with password validation
- Login/logout functionality
- Each user can only see and manage their own todos

### Todo Management
- **Create**: Add new todos with title and optional description
- **View**: See all your todos in a clean list view
- **Toggle**: Mark todos as complete or incomplete
- **Delete**: Remove todos you no longer need

### User Interface
- Modern, gradient background design
- Responsive layout
- Clear visual distinction between completed and pending todos
- Intuitive navigation

## Database

The project uses SQLite by default, which requires no additional configuration. The database file (`db.sqlite3`) will be created automatically when you run migrations.

## Development

To make changes to the database schema:

1. Modify the models in `todoapp/models.py`
2. Create migrations: `python manage.py makemigrations`
3. Apply migrations: `python manage.py migrate`

## Security Notes

- The `SECRET_KEY` in `settings.py` is for development only
- Change it before deploying to production
- Set `DEBUG = False` in production
- Configure `ALLOWED_HOSTS` appropriately

## License

This project is open source and available for educational purposes.
