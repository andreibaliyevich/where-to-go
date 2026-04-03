# where-to-go
 Where to Go


## Описание проекта

Where to go — это сайт-приложение, помогающее находить интересные места в вашем городе с отображением их на карте.

Места добавляются через административную панель Django. Для каждого места можно загружать фотографии, которые отображаются во всплывающих карточках на карте.


## Установка

Проект запускается с использованием виртуального окружения Python.

### Требования

- Python 3.8+
- virtualenv (или встроенный venv)

### Инструкция по установке

##### 1. Клонировать репозиторий

    git clone https://github.com/andreibaliyevich/where-to-go.git

##### 2. Перейти в папку проекта

    cd where-to-go

##### 3. Создать файл .env с переменными окружения в папке where_to_go

Пример:

    SECRET_KEY='Vash-secretniy-kluch'
    DEBUG=true
    ALLOWED_HOSTS=127.0.0.1

##### 4. Создать виртуальное окружение

    python -m venv venv

##### 5. Активировать виртуальное окружение

    source venv/bin/activate

##### 6. Установить зависимости

    pip install -r requirements.txt

##### 7. Применить миграции базы данных

    python manage.py migrate

##### 8. Создать суперпользователя

    python manage.py createsuperuser

##### 9. Загрузить данные о местах

    python manage.py load_place --url http://адрес/файла.json

Пример JSON-файла:

    {
        "title": "Антикафе Bizone",
        "imgs": [
            "https://raw.githubusercontent.com/devmanorg/where-to-go-places/master/media/1f09226ae0edf23d20708b4fcc498ffd.jpg",
            "https://raw.githubusercontent.com/devmanorg/where-to-go-places/master/media/6e1c15fd7723e04e73985486c441e061.jpg",
            "https://raw.githubusercontent.com/devmanorg/where-to-go-places/master/media/be067a44fb19342c562e9ffd815c4215.jpg"
        ],
        "description_short": "Настольные и компьютерные игры...",
        "description_long": "<p>Рядом со станцией метро «Войковская» открылось антикафе Bizone, в котором создание качественного отдыха стало делом жизни для всей команды...",
        "coordinates": {
            "lng": "37.50169",
            "lat": "55.816591"
        }
    }

##### 10. Запустить приложение

    python manage.py runserver
