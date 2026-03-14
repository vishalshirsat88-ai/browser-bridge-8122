markdown
Browser Bridge
===============

Browser Bridge is an AI-driven browser extension for cross-browser compatibility testing.

Installation
------------

1. Clone the repository
2. Install requirements with pip: `pip install -r requirements.txt`
3. Initialize the database: `flask db init`
4. Run the application: `gunicorn app:app --bind 0.0.0.0:$PORT`

Usage
-----

1. Access the application at `http://localhost:5000`
2. Sign up for an account
3. Log in to access the dashboard

Security
--------

* Users are stored in a SQLite database
* Passwords are hashed with Werkzeug's `generate_password_hash` function

Development
------------

* Clone the repository
* Install requirements with pip: `pip install -r requirements.txt`
* Run the application: `gunicorn app:app --bind 0.0.0.0:$PORT`
* Access the application at `http://localhost:5000`

License
-------

Browser Bridge is licensed under the MIT License.

