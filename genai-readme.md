# Cursor Agent Spec (VD09): Flask Clicker + Auth + PythonAnywhere

Это **жёсткая спецификация** для Cursor Agent (режим Auto).  
Цель: агент **создаёт код проекта** так, чтобы его можно было:
- запустить локально (`python main.py`)
- задеплоить на PythonAnywhere простым **upload файлов** (как в уроке)

---

## 0) Правила (очень важно)

1) **Не задавай вопросов**. Делай по этой спецификации.  
2) **Не меняй** файлы документации: `human-readme.md`, `genai-readme.md`, `README.md`, `.cursorrules`.  
3) **Не добавляй лишние фичи** (email, аватарки, лидерборды, админки, API, Docker, миграции и т.п.).  
4) **Не используй** Flask blueprint / application factory / сложные паттерны. Должен быть один объект `app = Flask(__name__)`.  
5) Python: **3.10+**.  
6) База данных: SQLite файл **`clicker.db`**.  
7) Тексты интерфейса (русские строки) должны быть **ровно** такими, как указано ниже.

---

## 1) Обязательная структура проекта

Создай файлы **точно** по этой структуре:

```
.
├── app/
│   ├── __init__.py
│   ├── models.py
│   ├── forms.py
│   ├── routes.py
│   └── templates/
│       ├── base.html
│       ├── index.html
│       ├── login.html
│       └── register.html
├── main.py
├── requirements.txt
└── .gitignore
```

---

## 2) Зависимости (requirements.txt)

Создай `requirements.txt` (пакеты строго эти):

```
Flask>=2.3
Flask-SQLAlchemy>=3.0
Flask-Bcrypt>=1.0
Flask-Login>=0.6
Flask-WTF>=1.1
```

---

## 3) .gitignore

Создай `.gitignore`, минимум:

- `.venv/`, `venv/`, `env/`
- `__pycache__/`, `*.pyc`
- `.idea/`, `.vscode/`
- `instance/`
- `*.db`
- `.DS_Store`

---

## 4) Код приложения (обязательные файлы)

### 4.1 app/__init__.py

Требования:
- Создай `app = Flask(__name__)`
- Настрой конфиг:
  - `SECRET_KEY` берём из переменной окружения, иначе fallback:
    - `os.environ.get("SECRET_KEY", "your_secret_key")`
  - `SQLALCHEMY_DATABASE_URI` = `sqlite:///clicker.db`
  - `SQLALCHEMY_TRACK_MODIFICATIONS` = `False`
- Инициализируй расширения:
  - `db = SQLAlchemy(app)`
  - `bcrypt = Bcrypt(app)`
  - `login_manager = LoginManager(app)`
  - `login_manager.login_view = 'login'`
- В конце файла импортируй маршруты и модели:
  - `from app import routes, models`

Содержимое файла (можно использовать 1-в-1, без изменений логики):

```python
import os

from flask import Flask
from flask_bcrypt import Bcrypt
from flask_login import LoginManager
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config["SECRET_KEY"] = os.environ.get("SECRET_KEY", "your_secret_key")
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///clicker.db"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

db = SQLAlchemy(app)
bcrypt = Bcrypt(app)

login_manager = LoginManager(app)
login_manager.login_view = "login"

from app import routes, models  # noqa: E402,F401
```

---

### 4.2 app/models.py

Требования:
- Импорты: `db`, `login_manager`
- Используй `UserMixin`
- Модель `User`:
  - наследование: `db.Model, UserMixin`
  - поля:
    - `id` int pk
    - `username` string(100) unique not null
    - `password` string(200) not null (bcrypt hash)
    - `clicks` int default 0
- `__repr__` возвращает: `f"User {self.username} - clicks: {self.clicks}"`
- user_loader:

```python
@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))
```

Содержимое:

```python
from flask_login import UserMixin

from app import db, login_manager


class User(db.Model, UserMixin):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(100), unique=True, nullable=False)
    password = db.Column(db.String(200), nullable=False)
    clicks = db.Column(db.Integer, default=0)

    def __repr__(self) -> str:
        return f"User {self.username} - clicks: {self.clicks}"


@login_manager.user_loader
def load_user(user_id: str):
    return User.query.get(int(user_id))
```

---

### 4.3 app/forms.py

Требования:
- Только username + password + confirm_password (для регистрации)
- Тексты кнопок:
  - регистрация: **`Регистрация`**
  - вход: **`Вход`**
- Валидация уникальности username:
  - сообщение: **`Такое имя уже существует.`**

Содержимое:

```python
from flask_wtf import FlaskForm
from wtforms import PasswordField, StringField, SubmitField
from wtforms.validators import DataRequired, EqualTo, Length, ValidationError

from app.models import User


class RegistrationForm(FlaskForm):
    username = StringField("Username", validators=[DataRequired(), Length(min=2, max=20)])
    password = PasswordField("Password", validators=[DataRequired()])
    confirm_password = PasswordField(
        "Confirm Password", validators=[DataRequired(), EqualTo("password")]
    )
    submit = SubmitField("Регистрация")

    def validate_username(self, username):
        user = User.query.filter_by(username=username.data).first()
        if user:
            raise ValidationError("Такое имя уже существует.")


class LoginForm(FlaskForm):
    username = StringField("Username", validators=[DataRequired()])
    password = PasswordField("Password", validators=[DataRequired()])
    submit = SubmitField("Вход")
```

---

### 4.4 app/routes.py

Требования:
- Роуты должны называться **точно**:
  - `index`, `register`, `login`, `logout`, `click`
- Доступ:
  - `/` и `/click` защищены `@login_required`
  - `/login` и `/register` доступны анонимным, но если пользователь уже вошёл — редирект на `index`
- Логика:
  - Регистрация:
    - хешируем пароль bcrypt
    - создаём User(clicks по умолчанию = 0)
    - flash: **`Вы успешно зарегистрировались!`** c категорией `success`
    - redirect на `login`
  - Логин:
    - проверяем username
    - bcrypt.check_password_hash
    - при успехе login_user и redirect на `index`
    - при ошибке flash: **`Неверно введены данные аккаунта`** c категорией `danger`
  - Логаут:
    - logout_user()
    - redirect на login
  - click:
    - `current_user.clicks += 1`
    - `db.session.commit()`
    - redirect на index

Содержимое:

```python
from flask import flash, redirect, render_template, url_for
from flask_login import current_user, login_required, login_user, logout_user

from app import app, bcrypt, db
from app.forms import LoginForm, RegistrationForm
from app.models import User


@app.route("/")
@login_required
def index():
    return render_template("index.html")


@app.route("/register", methods=["GET", "POST"])
def register():
    if current_user.is_authenticated:
        return redirect(url_for("index"))

    form = RegistrationForm()
    if form.validate_on_submit():
        hashed_password = bcrypt.generate_password_hash(form.password.data).decode("utf-8")
        user = User(username=form.username.data, password=hashed_password)
        db.session.add(user)
        db.session.commit()
        flash("Вы успешно зарегистрировались!", "success")
        return redirect(url_for("login"))

    return render_template("register.html", form=form)


@app.route("/login", methods=["GET", "POST"])
def login():
    if current_user.is_authenticated:
        return redirect(url_for("index"))

    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(username=form.username.data).first()
        if user and bcrypt.check_password_hash(user.password, form.password.data):
            login_user(user)
            return redirect(url_for("index"))

        flash("Неверно введены данные аккаунта", "danger")

    return render_template("login.html", form=form)


@app.route("/logout")
def logout():
    logout_user()
    return redirect(url_for("login"))


@app.route("/click")
@login_required
def click():
    current_user.clicks += 1
    db.session.commit()
    return redirect(url_for("index"))
```

---

## 5) Шаблоны (app/templates/*.html)

### 5.1 base.html

Требования:
- Bootstrap 5 подключён через CDN
- Навигация:
  - всегда: **Игра**
  - если авторизован: **Выход из аккаунта**
  - если не авторизован: **Вход в аккаунт**, **Регистрация**
- Flash‑сообщения показываются как Bootstrap alerts
- Должен быть `{% block content %}{% endblock %}`

Содержимое:

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Кликер</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-light bg-light border-bottom">
  <div class="container">
    <a class="navbar-brand" href="{{ url_for('index') }}">Игра</a>

    <div class="ms-auto d-flex gap-2">
      {% if current_user.is_authenticated %}
        <a class="btn btn-outline-secondary btn-sm" href="{{ url_for('logout') }}">Выход из аккаунта</a>
      {% else %}
        <a class="btn btn-outline-primary btn-sm" href="{{ url_for('login') }}">Вход в аккаунт</a>
        <a class="btn btn-primary btn-sm" href="{{ url_for('register') }}">Регистрация</a>
      {% endif %}
    </div>
  </div>
</nav>

<main class="container py-4">
  {% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
      {% for category, message in messages %}
        <div class="alert alert-{{ category }} mb-3" role="alert">{{ message }}</div>
      {% endfor %}
    {% endif %}
  {% endwith %}

  {% block content %}{% endblock %}
</main>
</body>
</html>
```

---

### 5.2 index.html

Требования:
- Заголовок: **Кликер!**
- Текст: **Количество кликов - {{ current_user.clicks }}**
- Кнопка: **Кнопка** → `url_for('click')`

Содержимое:

```html
{% extends 'base.html' %}
{% block content %}
  <div class="row justify-content-center">
    <div class="col-12 col-md-8 col-lg-6">
      <div class="card">
        <div class="card-body">
          <h1 class="h3 mb-3">Кликер!</h1>
          <p class="mb-4">Количество кликов - <strong>{{ current_user.clicks }}</strong></p>
          <a class="btn btn-success" href="{{ url_for('click') }}">Кнопка</a>
        </div>
      </div>
    </div>
  </div>
{% endblock %}
```

---

### 5.3 login.html

Требования:
- Заголовок: **Вход**
- form:
  - method POST
  - action `url_for('login')`
  - `{{ form.hidden_tag() }}` обязательно
- Поля: username, password
- submit: `form.submit`

Содержимое:

```html
{% extends 'base.html' %}
{% block content %}
  <div class="row justify-content-center">
    <div class="col-12 col-md-8 col-lg-6">
      <h1 class="h3 mb-3">Вход</h1>

      <form method="post" action="{{ url_for('login') }}">
        {{ form.hidden_tag() }}

        <div class="mb-3">
          {{ form.username.label(class_="form-label") }}
          {{ form.username(class_="form-control") }}
        </div>

        <div class="mb-3">
          {{ form.password.label(class_="form-label") }}
          {{ form.password(class_="form-control") }}
        </div>

        <div class="d-grid">
          {{ form.submit(class_="btn btn-primary") }}
        </div>
      </form>
    </div>
  </div>
{% endblock %}
```

---

### 5.4 register.html

Требования:
- Заголовок: **Регистрация**
- form:
  - method POST
  - action `url_for('register')` (не login!)
  - `{{ form.hidden_tag() }}` обязательно
- Поля: username, password, confirm_password
- submit: `form.submit`

Содержимое:

```html
{% extends 'base.html' %}
{% block content %}
  <div class="row justify-content-center">
    <div class="col-12 col-md-8 col-lg-6">
      <h1 class="h3 mb-3">Регистрация</h1>

      <form method="post" action="{{ url_for('register') }}">
        {{ form.hidden_tag() }}

        <div class="mb-3">
          {{ form.username.label(class_="form-label") }}
          {{ form.username(class_="form-control") }}
        </div>

        <div class="mb-3">
          {{ form.password.label(class_="form-label") }}
          {{ form.password(class_="form-control") }}
        </div>

        <div class="mb-3">
          {{ form.confirm_password.label(class_="form-label") }}
          {{ form.confirm_password(class_="form-control") }}
        </div>

        <div class="d-grid">
          {{ form.submit(class_="btn btn-success") }}
        </div>
      </form>
    </div>
  </div>
{% endblock %}
```

---

## 6) main.py (entrypoint)

Требования:
- Должен экспортировать `app` (для WSGI на PythonAnywhere)
- При запуске локально: стартует debug‑сервер
- Перед стартом создаёт БД (как в уроке)

Содержимое:

```python
from app import app, db
from app.models import User  # noqa: F401

with app.app_context():
    db.create_all()

if __name__ == "__main__":
    app.run(debug=True)
```

---

## 7) Критичные проверки (агент обязан сам проверить)

1) В `routes.py` **везде** `RegistrationForm()` и `LoginForm()` (со скобками).  
2) В шаблонах есть `{{ form.hidden_tag() }}`.  
3) `register.html` отправляет на `url_for('register')`.  
4) В `models.py` класс: `class User(db.Model, UserMixin):`  
5) В `__init__.py` импорт `routes, models` **в самом конце**.  
6) Команда `python main.py` не падает и открывает сайт на `127.0.0.1:5000`.

Готово.
