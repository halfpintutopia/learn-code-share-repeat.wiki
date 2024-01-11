# Deploy Unified Django‐React Project on Heroku

The current project structure is a practical approach for deploying a full-stack application with a separate frontend and backend for the following reasons:

1. **Separation of Concerns**: Keeping the frontend and backend code in separate directories helps maintain a clear separation of concerns. This makes the codebase easier to understand and manage, especially for larger teams where different people might be working on the frontend and backend.

2. **Scalability**: This structure allows the frontend and backend to scale independently. If you need to add more features to the frontend or backend, you can do so without affecting the other part.

3. **Flexibility**: If you decide to switch to a different frontend or backend framework in the future, having them in separate directories will make the transition easier.

4. **Unified Deployment**: Despite the separation, using a `Procfile` and unified deployment process ensures the entire application can be built, deployed, and scaled as a single unit on Heroku.

---

Set the following configuration variables in Heroku:

* `BUILDPACK_URL`: `https://github.com/heroku/heroku-buildpack-multi.git`
* `CLOUDINARY_API_KEY`
* `CLOUDINARY_NAME`
* `CLOUDINARY_SECRET`
* `CLOUDINARY_URL`
* `DATABASE_URL`
* `DJANGO_ALLOWED_HOSTS`: `heroku-app-name.herokuapp.com`
* `SECRET_KEY`

Via the GUI:

1. Login to Heroku
2. Got to Settings tab
3. Scroll to `Config Vars`
4. Click `Reveal Config Vars`
5. Add key value pair


Via console:

`heroku config:set KEY=value --app heroku_app`

---

General file structure:

```bash
├── backend  <-- This directory contains your Django project. It includes your Django apps, settings, and other backend code.
│   ├── app
│   │   ├── asgi.py
│   │   ├── permissons.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── manage.py
│   ├── requirements.txt  <-- This file lists the Python packages that your Django app needs. Heroku uses this file to install these packages.
│   ├── runtime.txt
├── docs
├── frontend  <-- This directory contains your React app. It includes your React components, static files, and other frontend code.
│   ├── index.html
│   ├── package.json
│   ├── public
│   ├── src
│   │   ├── components
│   ├── vite.config.js
├── Procfile  <-- This file tells Heroku how to run your app. It includes commands to run your Django server and build your React app.
└── .buildpacks
└── .env
└── staticfiles
```

---

Add buildpacks:

```bash
touch .buildpacks
```

Add the following buildpacks to the file:

```bash
backend=https://github.com/heroku/heroku-buildpack-python.git
frontend=https://github.com/heroku/heroku-buildpack-nodejs.git
```

---

In Heroku, add the following URL to Buildpacks:

* `https://github.com/negativetwelve/heroku-buildpack-subdir`

---

Ensure the following is in the settings.py file:

```python
from dotenv import load_dotenv, find_dotenv

import os
import dj_database_url

if os.path.exists(find_dotenv()):
    load_dotenv(find_dotenv())

...

ROOT_DIR = BASE_DIR.parent

...

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
        'rest_framework.authentication.SessionAuthentication',
    ),
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
    "DATETIME_FORMAT": "%d %b %Y",
}

if not DEBUG:
    REST_FRAMEWORK = {
        "DEFAULT_RENDERER_CLASSES": ("rest_framework.renderers.JSONRenderer",)
    }

ALLOWED_HOSTS = os.environ.get('DJANGO_ALLOWED_HOSTS', '').split(' ')

if not DEBUG:
    BASE_URL = "https://" + ALLOWED_HOSTS[0]
else:
    BASE_URL = "http://" + ALLOWED_HOSTS[1]

if not DEBUG:
    # Instruct web browser to remember the HSTS policy for 3600 secs (1
    # hour), in this time if the user tries to access the website using HTTP
    # the browser automatically converts it to HTTPS - mitigates the risk of
    # man-in-the-middle attacks that can intercept and modify HTTP requests.
    SECURE_HSTS_SECONDS = 3600
    # Prevents browsers from interpreting files as a different MIME type
    # than declared by the server
    SECURE_CONTENT_TYPE_NOSNIFF = True
    # Prevents Cross-Site-Scripting (XSS) protections, by using sanitising
    # and filtering user input
    SECURE_BROWSER_XSS_FILTER = True
    # Redirects HTTP to HTTPs. All communication between client and server
    # is encrypted and secure
    SECURE_SSL_REDIRECT = True
    # Only send cookie over HTTPS connection
    SESSION_COOKIE_SECURE = True
    # Only send Cross-Site-Request-Forgery (CSRF) over HTTPS connection
    CSRF_COOKIE_SECURE = True
    # Prevents the site from being embedded in any frame, protect from
    # clickjacking attacks
    X_FRAME_OPTIONS = "DENY"
    # Ensures the HSTS policy is applied to the main domain and its
    # subdomains - enhancing security
    SECURE_HSTS_INCLUDE_SUBDOMAINS = True
    # Allows the website to be included in the HSTS Preload list. Ensures
    # that the browser is always accessible via HTTPS (from first visit)
    SECURE_HSTS_PRELOAD = True
    # Allows the app to detect the original protocol used by the client
    # before it reached the proxy (useful when Django app is deployed behind
    # reverse proxy (e.g. Nginx / Apache)
    SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
    # `same-origin` ensures the referrer information is only sent when
    # navigating to the same origin, helping protect user privacy
    SECURE_REFERRER_POLICY = "same-origin"

INSTALLED_APPS = [
    ...
    'corsheaders',
    ...
    'cloudinary_storage',
    'cloudinary',
    'rest_framework',
    'rest_framework_simplejwt',
    'users',
    'videos',
    'assessment',
    'feedback',
    "django_filters",
]

SITE_ID = 1

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    ...
    'whitenoise.middleware.WhiteNoiseMiddleware',
    ...
]

if 'CLIENT_ORIGIN' in os.environ:
    CORS_ALLOWED_ORIGINS = [
        os.environ.get('CLIENT_ORIGIN')
    ]
else:
    CORS_ALLOWED_ORIGIN_REGEXES = [
        r"^https://.*\.gitpod\.io$",
    ]

if DEBUG:
    CORS_ALLOW_ALL_ORIGINS = True
    CORS_ALLOWED_CREDENTIALS = True
    CORS_ORIGIN_WHITELIST = (
        "http://localhost:8000",
    )

TEMPLATES = [
    {
        ...
        'DIRS': [
            os.path.join(ROOT_DIR, "frontend", "build")
        ],
        ...
    },
]

if DEBUG:
    DATABASES = {
        "default": {
            "ENGINE": os.environ.get("SQL_ENGINE", "django.db.backends.sqlite3"),
            "NAME": os.environ.get("SQL_DATABASE", os.path.join(BASE_DIR, "db.sqlite3")),
            "USER": os.environ.get("SQL_USER", "user"),
            "PASSWORD": os.environ.get("SQL_PASSWORD", "password"),
            "HOST": os.environ.get("SQL_HOST", "localhost"),
            "PORT": os.environ.get("SQL_PORT", "5432"),
        }
    }
else:
    DATABASES = {
        "default": dj_database_url.parse(os.environ.get("DATABASE_URL")),
    }

STATICFILES_STORAGE = (
    "cloudinary_storage.storage.StaticHashedCloudinaryStorage"
)
STATIC_ROOT = os.path.join(ROOT_DIR, "staticfiles")
STATICFILES_DIRS = [os.path.join(ROOT_DIR, "frontend", "build", "assets")]

WHITENOISE_ROOT = os.path.join(ROOT_DIR, "frontend", "build")

CLOUDINARY_URL = os.environ.get('CLOUDINARY_URL')
CLOUDINARY_STORAGE = {
    "CLOUD_NAME": os.environ.get("CLOUDINARY_NAME"),
    "API_KEY": os.environ.get("CLOUDINARY_API_KEY"),
    "API_SECRET": os.environ.get("CLOUDINARY_SECRET"),
}

DEFAULT_FILE_STORAGE = "cloudinary_storage.storage.MediaCloudinaryStorage"

if not DEBUG:
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
    EMAIL_HOST = "smtp.sendgrid.net"
    EMAIL_PORT = 587
    EMAIL_USE_TLS = True
    EMAIL_HOST_USER = "apikey"
    EMAIL_HOST_PASSWORD = os.environ.get("SENDGRID_API")
    DEFAULT_FROM_EMAIL = os.environ.get("SENDGRID_FROM_EMAIL")
else:
    EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

---

Set `TemplateView` so that frontend URLs are correct in `urls.py`, and add `api` prefix:

```python
from django.conf import settings
from django.contrib import admin
from django.urls import path, include, re_path
from django.views.generic import TemplateView

urlpatterns = [
    path('admin/', admin.site.urls),
    path("api/api-auth/", include("rest_framework.urls")),
    path("api/", include("users.urls")),
    path("api/", include("videos.urls")),
    path("api/", include("feedback.urls")),
    path("api/", include("assessment.urls")),
]

if not settings.DEBUG:
    urlpatterns += re_path(".*", TemplateView.as_view(template_name="index.html")),
```

---

Ensure the `index.html` file is in `backend`.

---

Add runtime file:

```bash
cd backend && echo "python-3.9.16" >> runtime.txt
```

---

Create Vite config file:

```javascript
import {defineConfig} from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    strictPort: true,
  },
  build: {
    outDir: 'build',
  }
});
```

---

Add `staticfiles` directory in root directory:

```bash
mkdir -p staticfiles && touch staticfiles/.gitignore
```

---

Create a Procfile:

```bash
release: python backend/manage.py makemigrations && python backend/manage.py migrate
web: cd backend && gunicorn app.wsgi --log-file -
worker: cd frontend && yarn build && yarn preview
```