# Building a Blog Application

This project was built while following *Django 5 By Example* by Antonio Melé.

It is a full Django blog application including posts, comments, tagging, pagination, email sharing, RSS feeds, sitemap, and full-text search.

---

## Features

- Blog post system (create, read, update, delete)
- Django admin customization
- SEO-friendly URLs (slugs, canonical URLs)
- Pagination system
- Email sharing functionality
- Comment system with moderation
- Tagging system (django-taggit)
- Related posts functionality
- Custom template tags and filters
- Markdown support for post content
- RSS feed for blog posts
- XML sitemap for SEO
- PostgreSQL full-text search
- Trigram similarity search
- Docker support for development

---

## Tech Stack

- Python 3.12
- Django 5
- PostgreSQL
- Docker & Docker Compose
- django-taggit
- Markdown
- Gunicorn (production-ready setup concepts)

---

## Requirements

```text
asgiref==3.9.1
Django==5.0.14
django-taggit==6.1.0
python-decouple==3.8
sqlparse==0.5.3
tzdata==2025.2
```

## Installation

```bash
git clone https://github.com/jeanmarc-webdev/building-a-blog-application.git
cd building-a-blog-application
```

### Create Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Database Setup

```bash
python manage.py migrate
python manage.py createsuperuser
```

---

## Run Project

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

## Main Modules

- Blog App (posts, detail, pagination)
- Comments System
- Tagging System
- Email Sharing System
- RSS Feed
- Sitemap
- Search System (PostgreSQL + trigram similarity)

---

## Notes

- Built while following *Django 5 By Example*
- Focus on real-world Django architecture
- Demonstrates production-level blog features

---

##  Repository Links

https://github.com/jeanmarc-webdev/building-a-blog-application-portfolio

