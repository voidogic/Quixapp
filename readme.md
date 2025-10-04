# Quizapp

A Django-based web application for managing quizzes, students, and teachers.

## Features

- User authentication for students and teachers
- Teachers can create, update, and delete quizzes and questions
- Students can take quizzes and view their results
- Admin interface for managing users and data

## Project Structure

```
Quizapp/
├── classroom/         # Main app: models, views, forms, templates
├── django_school/     # Django project settings and URLs
├── manage.py          # Django management script
├── requirements.txt   # Python dependencies
├── README.md          # Project documentation
├── db.sqlite3         # SQLite database (created after migrations)
└── seven/             # Virtual environment (do not edit)
```

## Getting Started

### Prerequisites

- Python 3.x
- Django (see `requirements.txt` for exact version)

### Installation

1. **Clone the repository**
   ```sh
   git clone https://github.com/yourusername/quizapp.git
   cd quizapp
   ```

2. **Create and activate a virtual environment**
   ```sh
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   ```

4. **Apply migrations**
   ```sh
   python manage.py migrate
   ```

5. **Create a superuser (optional, for admin access)**
   ```sh
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```sh
   python manage.py runserver
   ```

7. **Access the app**
   Open your browser and go to [http://localhost:8000/](http://localhost:8000/)

## Usage

- Teachers can log in and manage quizzes via the `/teachers/` route.
- Students can log in and take quizzes via the `/students/` route.
- Admins can manage users and data at `/admin/`.

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License.
