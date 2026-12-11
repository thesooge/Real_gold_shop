# Real Gold Shop

A Django e-commerce platform for an online gold shop, built with a focus on secure checkout, role-based access, and scheduled background jobs.

## Features

- Product catalog and store management (`store` app)
- Role-based access control (RBAC) for customers and admins
- Online payment integration via Zarinpal (`django-zarinpal`)
- Scheduled tasks with `django-crontab` (e.g. periodic price/store jobs)
- Obfuscated public IDs with `django-hashid-field`
- Internationalization setup (`locale/`, gettext)
- Image handling with Pillow

## Tech stack

- Python · Django 5.2
- SQLite/PostgreSQL-ready Django ORM
- Zarinpal payment gateway · Zeep (SOAP) · Requests
- HTML/CSS/JavaScript templates

## Getting started

```bash
git clone https://github.com/thesooge/Real_gold_shop.git
cd Real_gold_shop
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

> Note: `requirements.txt` currently references a local `python-dotenv` wheel path; replace it with `python-dotenv` from PyPI if installation fails on your machine.

## Author

Mohammadreza Baheriosgouei — AI & Data Science student at JMU Würzburg, backend developer.
