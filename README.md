# Блогикум

Учебный проект на Django 5.1.1 и Python 3.12. Пользователи могут вести блог, добавлять изображения, планировать публикации и комментировать записи. Категории и места создаются в админке.

## Запуск на macOS и Linux

Из корня репозитория выполните

```bash
python3.12 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Откройте [главную страницу](http://127.0.0.1:8000/). Для загрузки примеров в пустую базу выполните `python blogicum/manage.py loaddata db.json`. Для доступа к админке создайте пользователя командой `python blogicum/manage.py createsuperuser`.

Письма для сброса пароля сохраняются в `blogicum/sent_emails/`, изображения — в `blogicum/media/`. Настройки предназначены для локального запуска.

## Проверка

```bash
python -m pytest
python -m flake8
python blogicum/manage.py makemigrations --check --dry-run
```
