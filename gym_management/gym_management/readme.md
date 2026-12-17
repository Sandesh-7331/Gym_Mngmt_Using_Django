# Gym Management System

The Gym Management System is a Django web application for managing gym members and memberships. It provides CRUD operations for member records and a Django admin interface.

## Features

- Create, view, update, and delete gym member records
- Store member name, age, city, and membership type
- Choose from Monthly, Quarterly, or Yearly membership plans
- Manage member records through Django Admin
- Responsive Bootstrap 5 interface

## Technology

- Python
- Django
- Django REST Framework
- SQLite
- Gunicorn
- WhiteNoise
- Bootstrap 5

## Getting Started

### Requirements

- Python 3.10 or newer
- pip
- Virtual environment support

### Installation

1. Open a terminal in the repository directory.

2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. Move into the Django project directory and install dependencies:

   ```powershell
   cd gym_management
   pip install -r requirement.txt
   ```

4. Create a `.env` file in `gym_management/`:

   ```env
   SECRET_KEY=replace-with-a-secure-secret-key
   DEBUG=True
   ```

5. Apply migrations:

   ```powershell
   python manage.py migrate
   ```

6. Create an administrator account:

   ```powershell
   python manage.py createsuperuser
   ```

7. Start the development server:

   ```powershell
   python manage.py runserver
   ```

8. Open:

   - Members: http://127.0.0.1:8000/members/
   - Admin: http://127.0.0.1:8000/admin/

## Member Data

| Field | Description |
| --- | --- |
| Name | Full name of the gym member |
| Age | Positive integer age |
| City | Member's city |
| Membership | Monthly, Quarterly, or Yearly |

## Routes

| Route | Purpose |
| --- | --- |
| `/members/` | Display all members |
| `/members/add/` | Add a new member |
| `/members/edit/<id>/` | Edit an existing member |
| `/members/delete/<id>/` | Delete a member after confirmation |
| `/admin/` | Django administration panel |

## Project Structure

```text
gym_management/
├── manage.py
├── requirement.txt
├── gym_management/
│   ├── settings.py
│   ├── urls.py
│   └── readme.md
└── members/
    ├── migrations/
    ├── templates/
    ├── admin.py
    ├── forms.py
    ├── models.py
    ├── urls.py
    └── views.py
```

## Testing

Run the test suite from the Django project directory:

```powershell
python manage.py test
```

## Static Files

Collect static files before deployment:

```powershell
python manage.py collectstatic
```

The application uses WhiteNoise to serve static files.