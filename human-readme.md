# VD09: Flask‑кликер на Python + деплой на PythonAnywhere (Cursor)

Домашка по уроку: **повторить действия эксперта** и в итоге **прикрепить ссылку на опубликованный сайт** (PythonAnywhere).

---

## Что в итоге нужно сдать

1) **Ссылка на сайт** вида `https://<ваш_username>.pythonanywhere.com`  
2) (Желательно, если в курсе принято) **ссылка на GitHub‑репозиторий** с кодом

---

## Что понадобится

- **Cursor** (режим Agent → Auto)
- **Python 3.10+** и `pip`
- **Git** (для репозитория)
- Аккаунты: **GitHub**, **PythonAnywhere**
- (Опционально) ChatGPT/LLM для красоты шаблонов (в уроке так и делали)

---

## 1) Генерируем проект через Cursor (как «вайб‑кодинг»)

### 1.1 Создай папку проекта
Пример:
```bash
mkdir flask-clicker-pythonanywhere
cd flask-clicker-pythonanywhere
```

### 1.2 Скопируй файлы из этого архива в корень проекта
В корне должны лежать:
- `genai-readme.md` (жёсткая спецификация для Cursor‑агента)
- `.cursorrules` (правила именно под этот проект)
- `human-readme.md` (эта инструкция)
- `README.md` (для GitHub)

> Важно: `.cursorrules` должен лежать **в корне**, иначе Cursor может его не подхватить.

### 1.3 Запусти Cursor Agent
1) Открой папку проекта в Cursor  
2) Открой файл `genai-readme.md` (чтобы агент «видел» спецификацию)  
3) В Cursor открой **Agent** и включи режим **Auto**  
4) Вставь команду агенту:

```
Прочитай genai-readme.md и создай проект строго по спецификации.
Не изменяй human-readme.md, genai-readme.md, README.md и .cursorrules.
После генерации проверь, что приложение запускается командой python main.py.
```

Дальше агент должен создать код и файлы проекта (включая `requirements.txt` и `.gitignore`).

---

## 2) Локальный запуск и проверка (перед деплоем)

### 2.1 Виртуальное окружение (рекомендуется)

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2.2 Установка зависимостей
```bash
pip install -r requirements.txt
```

### 2.3 Запуск
```bash
python main.py
```

Открой в браузере:
- `http://127.0.0.1:5000`

### 2.4 Мини‑чек теста (важно сделать до деплоя)
- [ ] Открыть `/register` → зарегистрировать нового пользователя
- [ ] Зайти через `/login`
- [ ] Нажать кнопку на кликере несколько раз → счётчик растёт
- [ ] Выйти `/logout`
- [ ] Войти снова → счётчик сохранился

Если локально уже есть ошибки — на PythonAnywhere будет сложнее. Исправь локально.

---

## 3) (Опционально) «Красота» как в уроке (Bootstrap)

В уроке эксперт копировал HTML и просил нейросеть:
- «Подключи bootstrap к данному файлу и сделай его красивым»
- «bootstrap подключен к базовому шаблону, сделай этот файл красивым»

Если хочешь повторить:
1) Возьми `app/templates/base.html`
2) Отправь в ChatGPT промпт:
   ```
   Подключи Bootstrap 5 к этому шаблону и сделай аккуратный navbar + контейнер + вывод flash-сообщений.
   ```
3) Аналогично улучши `index.html`, `login.html`, `register.html`

> Частая ошибка из урока: в `register.html` иногда остаётся `action="{{ url_for('login') }}"` из копипаста логина. Должно быть `url_for('register')`.

---

## 4) Деплой на PythonAnywhere — очень подробно, по шагам

Ниже — максимально «в лоб», чтобы не потеряться.

### 4.0 Важно понимать
- На PythonAnywhere сайт живёт по адресу: `https://<username>.pythonanywhere.com`
- После загрузки/правок кода почти всегда нужно нажимать **Reload** в разделе **Web**
- 90% ошибок деплоя — это:
  - не установлены зависимости (ModuleNotFoundError)
  - файлы загружены не в те папки
  - неправильно настроен WSGI (редко, но бывает)
  - забыли Reload

---

### 4.1 Регистрация и вход
1) Открой сайт PythonAnywhere  
2) Нажми **Start running Python in less than a minute!**  
3) Выбери **Create a Beginner account** (бесплатный)  
4) Заполни:
   - **Username** — это будет поддомен твоего сайта
   - Email, Password
5) Дойди до Dashboard (панели)

> Если появится предупреждение про неподтверждённую почту — сайт всё равно можно делать, но лучше подтвердить, чтобы не потерять доступ.

---

### 4.2 Создание Web App (Flask)
1) В верхнем меню PythonAnywhere нажми **Web**  
   (или на Dashboard кнопку **Open Web tab**)  
2) Нажми **Add a new web app**  
3) Нажми **Next**  
4) Выбери **Flask**  
5) Выбери версию Python (как в уроке — **Python 3.10**, если есть)  
6) На шаге выбора файла приложения:
   - тебе покажут путь вида:  
     `/home/<username>/mysite/flask_app.py`
   - **удали имя файла** и впиши **`main.py`**, чтобы стало:  
     `/home/<username>/mysite/main.py`
7) Нажми **Next / Finish**

После этого ты увидишь страницу конфигурации и ссылку на сайт.

---

### 4.3 Включи бесплатные «3 месяца»
На странице конфигурации (раздел Web) найди блок про бесплатный период и кнопку:

**Run until 3 months from today**

Нажми её.  
PythonAnywhere просит делать это примерно раз в 3 месяца, чтобы сайт не отключили.

---

### 4.4 Загрузка файлов проекта (самый важный шаг)

#### 4.4.1 Открой файловый менеджер
1) Перейди в верхнем меню в **Files**
2) Открой папку:
   - `/home/<username>/mysite/`

Там будет дефолтный `main.py` от PythonAnywhere.

#### 4.4.2 Удали дефолтный main.py
- Удали `main.py` (иконка корзины)

#### 4.4.3 Загрузить свой main.py
- Нажми **Upload a file**
- Выбери **свой** `main.py` из проекта

#### 4.4.4 Воссоздай структуру папок (как в PyCharm на уроке)
В `/home/<username>/mysite/` создай папку **`app`**  
Внутри `app` создай папку **`templates`**

Итоговые пути должны быть:
- `/home/<username>/mysite/app/`
- `/home/<username>/mysite/app/templates/`

#### 4.4.5 Загрузить python‑файлы в /app
В папку `/mysite/app/` загрузи файлы:
- `__init__.py`
- `models.py`
- `forms.py`
- `routes.py`

#### 4.4.6 Загрузить HTML‑файлы в /app/templates
В папку `/mysite/app/templates/` загрузи:
- `base.html`
- `index.html`
- `login.html`
- `register.html`

#### 4.4.7 (Рекомендуется) Загрузить requirements.txt в /mysite
Чтобы удобнее ставить библиотеки, положи `requirements.txt` прямо в `/mysite/`.

---

### 4.5 Установка зависимостей на PythonAnywhere (очень важно)

Если зависимости не поставить — сайт упадёт с **500**, а в error log будет `ModuleNotFoundError`.

#### Вариант А (самый простой): поставить в user‑site packages
1) В меню PythonAnywhere открой **Consoles**
2) Запусти **Bash console**
3) Выполни:

```bash
cd ~/mysite
python3.10 -m pip install --user -r requirements.txt
```

Если у тебя другая версия Python, замени `python3.10` на ту, что выбрал при создании web app.

Проверка:
```bash
python3.10 -c "import flask, flask_sqlalchemy, flask_bcrypt, flask_login, flask_wtf; print('ok')"
```

#### Вариант B (если используешь virtualenv в Web tab)
Иногда PythonAnywhere создаёт virtualenv (путь видно в Web → Virtualenv).
Тогда:
```bash
source /home/<username>/.virtualenvs/<имя_venv>/bin/activate
cd ~/mysite
pip install -r requirements.txt
```

---

### 4.6 Правка main.py для деплоя (как делал эксперт)

На PythonAnywhere:
1) Files → открой `/mysite/main.py`
2) Удали блок запуска сервера:

```python
if __name__ == '__main__':
    app.run(debug=True)
```

3) Оставь только создание БД:

```python
from app import app, db
from app.models import User

with app.app_context():
    db.create_all()
```

4) Нажми **Save**

> Технически блок `if __name__ == '__main__'` и так не выполнится при импорте через WSGI, но в уроке его удаляли — повторяем.

---

### 4.7 Reload сайта
1) Перейди в **Web**
2) Нажми зелёную кнопку **Reload <твой_домен>**
3) Дождись завершения

---

### 4.8 Открой сайт и проверь
Нажми на ссылку домена сверху (например, `https://<username>.pythonanywhere.com`) и проверь:

- регистрация
- вход
- кликер (кнопка увеличивает счётчик)
- выход
- повторный вход (счётчик сохранился)

---

## 5) Если что-то пошло не так (диагностика 500 ошибок)

### 5.1 Где смотреть ошибки
PythonAnywhere → **Web** → блок **Log files**
- **Error log** (главный)
- Server log (реже нужен)

### 5.2 Самые частые причины и быстрые фиксы
**A) ModuleNotFoundError**
- Причина: не установлены зависимости  
- Фикс: см. шаг 4.5, затем Reload

**B) TemplateNotFound**
- Причина: HTML не в `/mysite/app/templates/`  
- Фикс: проверь пути и имена файлов, затем Reload

**C) ImportError / cannot import name app**
- Причина: в `main.py` не экспортируется переменная `app`  
- Фикс: `main.py` должен содержать `from app import app, db`

**D) CSRF / form.hidden_tag()**
- Причина: шаблон сломан или не передаёшь `form=form`  
- Фикс: проверь `render_template(..., form=form)` и `{{ form.hidden_tag() }}`

### 5.3 Если подозрение на WSGI
Web → ссылка **WSGI configuration file**.  
Обычно мастер всё настроит сам. Но если там импортирует не тот файл — проверь, чтобы было что-то вроде:

```python
import sys
path = '/home/<username>/mysite'
if path not in sys.path:
    sys.path.append(path)

from main import app as application
```

---

## 6) GitHub (для портфолио)

Когда локально всё работает:

```bash
git init
git add .
git commit -m "feat: release Flask clicker with auth, persistence and deploy docs"
git branch -M main
git remote add origin <URL_репозитория>
git push -u origin main
```

В `README.md` обнови ссылку **Live demo** на реальную ссылку PythonAnywhere.

---

## 7) Финальный чек‑лист перед сдачей

- [ ] Локально запускается: `python main.py`
- [ ] На PythonAnywhere загружены файлы в **правильные папки**
- [ ] На PythonAnywhere установлены зависимости (`pip install ...`)
- [ ] Нажат **Reload**
- [ ] Сайт открывается по публичной ссылке и работает (регистрация/логин/кликер/логаут)
- [ ] У тебя готова ссылка для сдачи

Удачи! Если что — всегда начинай с **Error log** на PythonAnywhere.
