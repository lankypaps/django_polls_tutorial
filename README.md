# Django Polls Tutorial

A simple polling application built following the official Django tutorial. This project demonstrates the basics of Django web development.

## Features

- Create polls with multiple choice options
- Vote on polls
- View poll results
- Admin interface for managing polls

## Technologies Used

- Python 3.14
- Django 6.0
- SQLite database

## Installation

1. Clone the repository:
```bash
git clone https://github.com/lankypaps/django_polls_tutorial.git
cd django_polls_tutorial
```

2. Create and activate a virtual environment:
```bash
python3 -m venv myenv
source myenv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python3 manage.py migrate
```

5. Create a superuser (for admin access):
```bash
python3 manage.py createsuperuser
```

6. Start the development server:
```bash
python3 manage.py runserver
```

7. Visit the application:
- Polls: http://127.0.0.1:8000/polls/
- Admin: http://127.0.0.1:8000/admin/

## Project Structure
```
djangotutorial/
├── manage.py
├── mysite/          # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── polls/           # Polls application
    ├── models.py    # Database models
    ├── views.py     # View functions
    ├── urls.py      # URL routing
    └── admin.py     # Admin configuration
```

## Learning Resources

This project follows the [official Django tutorial](https://docs.djangoproject.com/en/6.0/intro/tutorial01/).

## License

This is a learning project created for educational purposes.
