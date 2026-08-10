HireConnect - Django scaffold (SQLite) with plain HTML/CSS/JS frontend.

Run (dev):
  python -m venv .venv
  source .venv/bin/activate
  pip install -r backend/requirements.txt
  cd backend
  python manage.py makemigrations
  python manage.py migrate
  python manage.py createsuperuser
  python manage.py runserver

Templates and static files are under frontend/. Add apps to INSTALLED_APPS if needed.
