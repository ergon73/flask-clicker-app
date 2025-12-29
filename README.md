# Flask Clicker (VD09) — мини‑игра с авторизацией

Небольшое учебное веб‑приложение на Flask: регистрация/вход, сохранение прогресса и простая игра‑кликер.  
Проект сделан в рамках урока **VD09 (веб‑разработка на Flask + деплой на хостинг)** и подходит как мини‑проект в портфолио.

**Live demo:** `https://<your-username>.pythonanywhere.com` (замени на реальную ссылку после деплоя)

---

## Возможности

- Регистрация пользователя (username + пароль)
- Вход/выход (Flask‑Login)
- Защищённые страницы (`/` и `/click`)
- Кликер: счётчик кликов **хранится в SQLite** и сохраняется между сессиями
- Flash‑сообщения об ошибках/успехе

---

## Стек

- Python 3.10+
- Flask
- Flask‑SQLAlchemy + SQLite
- Flask‑Login
- Flask‑Bcrypt
- Flask‑WTF (формы + CSRF)

---

## Быстрый старт локально

```bash
# 1) создать venv (пример для macOS/Linux)
python3 -m venv .venv
source .venv/bin/activate

# 2) зависимости
pip install -r requirements.txt

# 3) запуск
python main.py
```

Открой: `http://127.0.0.1:5000`

---

## Деплой на PythonAnywhere

Подробная пошаговая инструкция лежит в `human-readme.md`.

Коротко (high-level):
1) PythonAnywhere → Web → Add a new web app → Flask → файл `/home/<username>/mysite/main.py`
2) Upload файлов проекта в `/mysite` (включая `app/` и `app/templates/`)
3) В Bash console:
   ```bash
   cd ~/mysite
   python3.10 -m pip install --user -r requirements.txt
   ```
4) Web → **Reload**
5) Открыть `https://<username>.pythonanywhere.com`

---

## Структура проекта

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

## Вайб‑кодинг с Cursor

Этот проект можно полностью воссоздать «с нуля» при помощи Cursor, если в пустую папку положить три служебных файла:

- `.cursorrules` — правила для агента Cursor:
  - описывает цель проекта (Flask‑кликер с авторизацией и деплоем на PythonAnywhere);
  - фиксирует жёсткие ограничения (один `app = Flask(__name__)`, имена роутов, русские тексты интерфейса и т.п.);
  - запрещает добавлять лишние фичи и менять документацию.
- `genai-readme.md` — техническая спецификация для агента:
  - по шагам описывает, какие файлы нужно создать;
  - даёт точные шаблоны кода для `app/__init__.py`, `models.py`, `forms.py`, `routes.py`, шаблонов HTML и `main.py`;
  - задаёт точный `requirements.txt` и `.gitignore`.
- `human-readme.md` — инструкция для человека:
  - рассказывает, как подготовить папку проекта и запустить Cursor в режиме Agent/Auto;
  - описывает локальный запуск и чек‑лист (register → login → click → logout → login);
  - даёт подробный пошаговый гайд по деплою на PythonAnywhere и диагностике ошибок.

### Как переиспользовать эти файлы

1. Создай новую папку проекта и скопируй в неё файлы: `.cursorrules`, `genai-readme.md`, `human-readme.md`, а также этот `README.md` (по желанию).
2. Открой папку в Cursor и открой файл `genai-readme.md`, чтобы агент «увидел» спецификацию.
3. Запусти Cursor Agent в режиме Auto и дай ему промпт в духе:

   ```text
   Прочитай genai-readme.md и создай проект строго по спецификации.
   Не изменяй human-readme.md, genai-readme.md, README.md и .cursorrules.
   После генерации проверь, что приложение запускается командой python main.py.
   ```

4. Дождись, пока агент сгенерирует файлы (`app/`, шаблоны, `main.py`, `requirements.txt`, `.gitignore`), затем следуй разделам «Быстрый старт локально» и «Деплой на PythonAnywhere» выше.

---

## Идеи для улучшений (если захочешь развивать в портфолио)

- Таблица лидеров (top users by clicks)
- Сброс прогресса / кнопка «начать заново»
- Миграции (Alembic / Flask‑Migrate)
- Хранение SECRET_KEY в env и отдельная конфигурация для prod/dev
- Деплой на Render / Fly.io / Railway (вместо upload на PythonAnywhere)

---

## Лицензия

MIT (если добавишь `LICENSE` в репозиторий).
