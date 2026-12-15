# Django Site

Докеризированный сайт на Django для экспериментов с Kubernetes.

Внутри контейнера Django приложение запускается с помощью Nginx Unit, не путать с Nginx. Сервер Nginx Unit выполняет сразу две функции: как веб-сервер он раздаёт файлы статики и медиа, а в роли сервера-приложений он запускает Python и Django. Таким образом Nginx Unit заменяет собой связку из двух сервисов Nginx и Gunicorn/uWSGI. [Подробнее про Nginx Unit](https://unit.nginx.org/).

## Как подготовить окружение к локальной разработке

Код в репозитории полностью докеризирован, поэтому для запуска приложения вам понадобится Docker. Инструкции по его установке ищите на официальных сайтах:

- [Get Started with Docker](https://www.docker.com/get-started/)

Вместе со свежей версией Docker к вам на компьютер автоматически будет установлен Docker Compose. Дальнейшие инструкции будут его активно использовать.

## Как запустить сайт для локальной разработки

Запустите базу данных и сайт:

```shell
$ docker compose up --build -d
```

- --build — собрать образы перед запуском;
- -d — запустить контейнеры в фоновом режиме.  
  Чтобы увидеть живые контейнеры в списке, выполните команду:

```shell
$ docker compose ps
```

Чтобы увидеть собранные образы, выполните команду:

```shell
$ docker images
```

Выполните миграции БД и создайте суперпользователя:

```shell
$ docker compose exec web python manage.py migrate # создаём/обновляем таблицы в БД
$ docker compose exec web python manage.py createsuperuser # создаём в БД учётку суперпользователя
```

Готово. Сайт будет доступен по адресу [http://127.0.0.1:8080](http://127.0.0.1:8080). Вход в админку находится по адресу [http://127.0.0.1:8080/admin/](http://127.0.0.1:8080/admin/).

## Как вести разработку

Все файлы с кодом Django смонтированы внутрь докер-контейнера. Вы можете редактировать их в привычном редакторе на компьютере.

- Изменения в шаблонах (HTML) и статике (CSS, JS) подхватываются сразу после обновления страницы в браузере.
- Для применения изменений в Python-коде (`.py`) достаточно перезапустить контейнер (пересборка образа не требуется):

```shell
$ docker compose restart web
```

### Остановить контейнеры

```shell
$ docker compose stop
```

### Остановить и удалить контейнеры

```shell
$ docker compose down
```

## Как обновить приложение из основного репозитория

Чтобы обновить приложение до последней версии, подтяните код из центрального окружения и пересоберите докер-образы:

```shell
$ git pull
$ docker compose up --build -d
```

`docker compose` сам пересоздаст контейнеры, если обнаружит изменения образов.

После обновления кода из репозитория стоит также обновить и схему БД. Вместе с коммитом могли прилететь новые миграции схемы БД, и без них код не запустится.

Чтобы не гадать заведётся код или нет — запускайте при каждом обновлении команду `migrate`. Если найдутся свежие миграции, то команда их применит:

```shell
$ docker compose exec web python manage.py migrate
…
Running migrations:
  No migrations to apply.
```

## Как добавить библиотеку в зависимости

В качестве менеджера пакетов для образа с Django используется [uv](https://github.com/astral-sh/uv) с файлом `requirements.txt`. Для установки новой библиотеки достаточно прописать её в файл `requirements.txt` и запустить сборку докер-образа:

```sh
$ docker compose up --build -d web
```

Аналогичным образом можно удалять библиотеки из зависимостей.

<a name="env-variables"></a>

## Переменные окружения

Образ с Django считывает настройки из переменных окружения:

`SECRET_KEY` -- обязательная секретная настройка Django. Это соль для генерации хэшей. Значение может быть любым, важно лишь, чтобы оно никому не было известно. [Документация Django](https://docs.djangoproject.com/en/4.2/ref/settings/#secret-key).

`DEBUG` -- настройка Django для включения отладочного режима. Принимает значения `TRUE` или `FALSE`. [Документация Django](https://docs.djangoproject.com/en/4.2/ref/settings/#std:setting-DEBUG).

`ALLOWED_HOSTS` -- настройка Django со списком разрешённых адресов. Если запрос прилетит на другой адрес, то сайт ответит ошибкой 400. Можно перечислить несколько адресов через запятую, например `127.0.0.1,192.168.0.1,site.test`. [Документация Django](https://docs.djangoproject.com/en/4.2/ref/settings/#allowed-hosts).

`DATABASE_URL` -- адрес для подключения к базе данных PostgreSQL. Другие СУБД сайт не поддерживает. [Формат записи](https://github.com/jacobian/dj-database-url#url-schema).

> **Для docker-compose** те же переменные задаются с префиксом `WEB_`:
> `WEB_SECRET_KEY`, `WEB_DEBUG`, `WEB_ALLOWED_HOSTS`.
> Значения для них указываются в файле `.env` (см. ниже), список переменных
> с примерами значений -- в `.env.example`.
> `WEB_DATABASE_URL` задавать не нужно: `docker-compose.yml` собирает
> `DATABASE_URL` из `POSTGRES_USER`, `POSTGRES_PASSWORD` и `POSTGRES_DB`.
> Если переменная не задана, используется значение по умолчанию
> из `docker-compose.yml`.

### Файл `.env` для docker compose

Значения переменных задаются в файле `.env` в корне проекта.
`docker compose` подхватывает его автоматически и подставляет значения
в подстановки `${...}` внутри `docker-compose.yml`.

!!! Важно. Файл `.env` не должен попасть в Git так как содержит секретные данные.
В Git попадает только шаблон `.env.example`. Файл `.env` исключён из Git
через `.gitignore`, поэтому его нужно создать локально:

```shell
# Скопируйте шаблон и отредактируйте значения
cp .env.example .env
```

Все переменные в `.env.example` заполнены учебными значениями, поэтому
шаг необязателен: без `.env` Compose возьмёт значения из подстановок
по умолчанию в `docker-compose.yml`. Файл нужен, если хотите переопределить
пароль БД или `SECRET_KEY` на своём компьютере.

## Развёртывание в Kubernetes

### Настройки приложения (ConfigMap)

Несекретные настройки Django вынесены в `k8s/django-config.yml` (объект
`ConfigMap` с именем `django-config`):

- `ALLOWED_HOSTS` -- домены, по которым доступен сайт. Новый домен нужно
  добавлять именно сюда;
- `DEBUG` -- режим отладки. Для развёрнутого приложения установлен `"False"`.

Деплоймент читает ConfigMap целиком через `envFrom: configMapRef`, поэтому
дублировать эти переменные в `django-deployment.yml` не нужно.

После правки `k8s/django-config.yml` примените его и перезапустите поды:

```shell
kubectl apply -f k8s/django-config.yml
kubectl rollout restart deployment/django-app
```

`rollout restart` обязателен: переменные окружения подставляются при создании
контейнера, без перезапуска `POD`, продолжит работать со старыми значениями.

### Создание секрета

Секрет содержит чувствительные данные: `SECRET_KEY` и `DATABASE_URL`.

!!! Важно `django-secret.yml` не должен попасть в Git так как содержит секретные данные. Чтобы его создать выполните следующий шаг:

```shell
# Скопируйте шаблон рядом с остальными манифестами
cp django-secret.example.yml k8s/django-secret.yml
# Отредактируйте k8s/django-secret.yml и подставьте свои значения
kubectl apply -f k8s/django-secret.yml
```

> **Не применяйте `django-secret.example.yml` напрямую** -- в нём заглушки
> вместо значений, приложение с ними не запустится.

### Запуск приложения

Можно запустить приложение в Kubernetes с помощью одной команды:

```shell
kubectl apply -f k8s
```

Или поочередно запустить манифесты из папки `k8s`:
Например:

```shell
kubectl apply -f k8s/django-deployment.yml
```

Дождитесь запуска подов:

```shell
kubectl get pods -l app=django-app --watch
```

### Миграции базы данных

Миграции схемы БД применяет `Job` из манифеста `k8s/commands/django-migrate.yml`.
Он запускает внутри контейнера `python manage.py migrate --noinput`.

Манифест лежит в подпапке `commands`, а `kubectl apply -f k8s` без флага `-R`
подпапки не обходит, поэтому файл нужно указать явно:

```shell
kubectl apply -f k8s/commands/django-migrate.yml
```

Проверить, что миграции применились:

```shell
kubectl get pods -l job-name=django-migrate
kubectl logs job/django-migrate
```

Повторно запустить миграции сразу нельзя: `Job` с именем `django-migrate` уже
существует в кластере, а повторный `kubectl apply` его не перезапускает.
Запустить миграции ещё раз можно двумя способами:

- дождаться, пока `Job` удалится автоматически. За это отвечает
  `ttlSecondsAfterFinished: 1800` -- через 30 минут после завершения;
- удалить старый `Job` вручную и применить манифест заново:

```shell
kubectl delete job django-migrate
kubectl apply -f k8s/commands/django-migrate.yml
```

### Очистка сессий

Устаревшие записи сессий удаляются из базы командой Django `clearsessions`.
В кластере она выполняется автоматически через `CronJob` из манифеста
`k8s/django-clearsessions.yml` -- раз в сутки, в 00:00.

Проверить, что `CronJob` создан:

```shell
kubectl get cronjob django-clearsessions
```

Запустить очистку вручную, не дожидаясь расписания:

```shell
kubectl create job django-clearsessions-manual --from=cronjob/django-clearsessions
```

Посмотреть логи ручного запуска:

```shell
kubectl logs job/django-clearsessions-manual
```

### Включение Ingress-контроллера

Ingress работает через контроллер nginx. В minikube он включается отдельно:

```shell
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

Дождитесь, пока поды контроллера перейдут в статус `Running`.

### Доступ по домену

Ingress принимает запросы на домен `star-burger.test`. Чтобы браузер на вашем
компьютере обращался по этому имени к кластеру, добавьте запись в файл `hosts`:

- Узнайте IP кластера:

  ```shell
  minikube ip
  ```

- Добавьте строку в файл `hosts`:
  - Windows: `C:\Windows\System32\drivers\etc\hosts`
  - Linux и macOS: `/etc/hosts`

  ```text
  <IP из minikube ip> star-burger.test
  ```

- Проверьте, что Ingress создан и получил адрес:

  ```shell
  kubectl get ingress
  ```

Сайт будет доступен по адресу [http://star-burger.test/](http://star-burger.test/).

> **Примечание для пользователей Windows 10 и Docker Desktop**
>
> Если Minikube запущен с драйвером Docker, IP-адрес, полученный командой
> `minikube ip`, может быть недоступен непосредственно из Windows из-за
> особенностей сетевого взаимодействия Docker Desktop.
>
> В этом случае используйте туннель Minikube:
>
> - Откройте PowerShell от имени администратора и запустите:
>
>   ```shell
>   minikube tunnel
>   ```
>
> - Не закрывайте терминал, пока используете сайт.
> - Вместо IP-адреса Minikube укажите в файле `hosts`:
>
>   ```text
>   127.0.0.1 star-burger.test
>   ```
>
> После этого сайт будет доступен по адресу
> [http://star-burger.test/](http://star-burger.test/).

> Домен `star-burger.test` указан в `k8s/ingress.yaml` и продублирован
> в `ALLOWED_HOSTS` внутри `k8s/django-config.yml`. Если меняете домен,
> поменяйте его в обоих файлах, иначе Django ответит ошибкой 400.
