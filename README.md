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

> **Важно:** Файл `.env` не должен попасть в Git, так как содержит секретные данные.
> В Git попадает только шаблон `.env.example`. Файл `.env` исключён из Git
> через `.gitignore`, поэтому его нужно создать локально:

```shell
# Скопируйте шаблон и отредактируйте значения
cp .env.example .env
```

Все переменные в `.env.example` заполнены учебными значениями, поэтому
шаг необязателен: без `.env` Compose возьмёт значения из подстановок
по умолчанию в `docker-compose.yml`. Файл нужен, если хотите переопределить
пароль БД или `SECRET_KEY` на своём компьютере.

## Развёртывание в Kubernetes

В Kubernetes приложение разворачивается в Minikube и использует собственную базу
PostgreSQL в кластере. Эта база не связана с PostgreSQL из `docker-compose.yml`:
локальное окружение и кластер настраиваются независимо друг от друга.

### PostgreSQL в Minikube через Helm

База данных устанавливается готовым OCI-чартом Bitnami PostgreSQL.

Текущая конфигурация:

- Helm Chart: Bitnami PostgreSQL 15.5.38;
- версия приложения PostgreSQL: 16.4.0;
- образ: `docker.io/bitnamilegacy/postgresql:16.4.0-debian-12-r14`;
- Namespace: `default`;
- Release: `postgres`;
- Service: `postgres-postgresql`, порт `5432`;
- DNS внутри кластера: `postgres-postgresql.default.svc.cluster.local`;
- постоянное хранилище создаётся автоматически через PVC;
- StorageClass: `standard`;
- размер PVC по умолчанию: `8Gi`.

Установка:

```shell
helm upgrade --install postgres oci://registry-1.docker.io/bitnamicharts/postgresql --version 15.5.38 --namespace default --set image.repository=bitnamilegacy/postgresql
```

Переопределение репозитория образа (`image.repository=bitnamilegacy/postgresql`)
необходимо из-за недоступности прежнего образа в `docker.io/bitnami`.

> **Важно:** `bitnamilegacy` -- архивный образ без обычной поддержки и обновлений.
> Этот вариант используется для учебного окружения и не рекомендуется для
> production.

Проверьте, что всё запустилось:

```shell
helm list
kubectl get pods,pvc,svc
kubectl rollout status statefulset/postgres-postgresql
```

### Первоначальная настройка PostgreSQL

Chart создаёт администратора `postgres` и генерирует ему пароль. Пароль хранится
в Kubernetes Secret `postgres-postgresql`, ключ `postgres-password`.

Получите пароль в PowerShell:

```powershell
$encoded = kubectl get secret postgres-postgresql -o jsonpath='{.data.postgres-password}'
$env:POSTGRES_PASSWORD = [System.Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

Подключитесь к PostgreSQL через временный клиентский Pod:

```powershell
kubectl run postgres-client --rm -it --restart=Never --namespace default --image=docker.io/bitnamilegacy/postgresql:16.4.0-debian-12-r14 --env="PGPASSWORD=$env:POSTGRES_PASSWORD" --command -- psql --host postgres-postgresql -U postgres -d postgres -p 5432
```

Флаг `--rm` удаляет временный Pod после выхода из `psql`, но не затрагивает
Pod PostgreSQL и его PVC.

В `psql` пользователь и база создаются вручную, с сохранением имён из `.env`:

```sql
CREATE ROLE test_k8s WITH LOGIN;
\password test_k8s
CREATE DATABASE test_k8s OWNER test_k8s;
```

Команда `\password` запросит пароль для роли интерактивно. Пароль прикладного
пользователя задаётся отдельно и должен совпадать с паролем в `DATABASE_URL`.

### Подключение Django к PostgreSQL в Kubernetes

Отдельная схема Secret не нужна: в существующем `django-secret` уже используются
ключи `SECRET_KEY` и `DATABASE_URL` (см. раздел «Создание секрета»). Для
Kubernetes `DATABASE_URL` должен указывать на Service новой базы:

```text
postgresql://test_k8s:<PASSWORD>@postgres-postgresql.default.svc.cluster.local:5432/test_k8s
```

где `<PASSWORD>` -- пароль роли `test_k8s`, заданный при настройке PostgreSQL.

После изменения Secret примените манифест и перезапустите Deployment:

```shell
kubectl apply -f k8s/
kubectl rollout restart deployment django-app
kubectl rollout status deployment django-app
```

> Изменение Secret не обновляет переменные окружения уже запущенного
> контейнера автоматически, поэтому после правки Secret необходим
> `rollout restart`.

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

В шаблоне `django-secret.example.yml` для `DATABASE_URL` приведены оба варианта:
для внешней базы на хосте (`host.minikube.internal:5433`) и для базы из
Helm-чарта в кластере (`postgres-postgresql.default.svc.cluster.local:5432`).
При использовании PostgreSQL в Minikube нужен второй вариант.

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
  `ttlSecondsAfterFinished: 300` -- через 5 минут после завершения;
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

## Перенос данных из Docker Compose в PostgreSQL Minikube (необязательно)

Этот раздел описывает однократный перенос существующей базы из локального
PostgreSQL в Docker Compose в PostgreSQL, развёрнутый через Helm в Minikube.
Например, так можно перенести данные с PostgreSQL 12.0 на PostgreSQL 16.4.0.
Для обычного развёртывания новой пустой базы этот раздел выполнять не нужно.

Дамп в формате `custom` создаётся командой `pg_dump -Fc` и восстанавливается
через `pg_restore`. В отличие от копирования файлов каталога данных, такой
способ подходит для переноса между разными основными версиями PostgreSQL.

### Подготовка окружений

Убедитесь, что исходная база Docker Compose запущена и принимает подключения:

```powershell
docker compose up -d db
docker compose exec db pg_isready -U test_k8s -d test_k8s
```

Перед восстановлением остановите Django в Kubernetes и приостановите CronJob,
чтобы приложение и очистка сессий не обращались к целевой базе во время переноса:

```powershell
kubectl patch cronjob django-clearsessions --type=merge -p '{"spec":{"suspend":true}}'
kubectl scale deployment django-app --replicas=0
kubectl get pods
kubectl get jobs
```

Убедитесь, что Pod Django остановлены, а у Job нет активных запусков. Приостановка
CronJob предотвращает создание новых Job, но не останавливает уже запущенные.

### Создание дампа исходной базы

Создайте архивный дамп внутри контейнера PostgreSQL 12:

```powershell
docker compose exec -T db sh -c "pg_dump -U test_k8s -d test_k8s -Fc -f /tmp/test_k8s.dump"
```

Скопируйте файл из контейнера во временную папку Windows:

```powershell
docker compose cp db:/tmp/test_k8s.dump "$env:TEMP/test_k8s.dump"
Get-Item "$env:TEMP/test_k8s.dump" | Select-Object Name, Length
```

Проверьте, что файл существует и имеет ненулевой размер. Дамп содержит данные
пользователей и хэши паролей, поэтому не добавляйте его в Git и храните как
резервную копию в безопасном месте.

### Копирование дампа в PostgreSQL Pod

В PowerShell перейдите во временную папку перед запуском `kubectl cp`. Это
обходит разбор двоеточия в абсолютном Windows-пути `C:\...` командой `kubectl`:

```powershell
Push-Location $env:TEMP
kubectl cp ./test_k8s.dump postgres-postgresql-0:/tmp/test_k8s.dump -n default
Pop-Location
```

Проверьте файл внутри Pod и прочитайте список объектов архива:

```powershell
kubectl exec postgres-postgresql-0 -- ls -lh /tmp/test_k8s.dump
kubectl exec postgres-postgresql-0 -- pg_restore -l /tmp/test_k8s.dump
```

### Восстановление данных в целевую базу

Перед восстановлением на стороне Minikube уже должны существовать роль
`test_k8s` и база `test_k8s`, владельцем которой является эта роль. Роль создаётся
при первоначальной настройке PostgreSQL; задайте ей тот же пароль, который
используется в `DATABASE_URL` Django.

Дамп одной базы, созданный `pg_dump`, не содержит глобальные роли PostgreSQL
и их пароли. Поэтому прикладную роль и её пароль необходимо подготовить отдельно.

Следующая команда удаляет и заново создаёт объекты целевой базы, которые входят
в дамп, а затем восстанавливает их из архива. Она заменяет текущее содержимое
таблиц данными исходной базы. Выполняйте её только после проверки дампа и при
понимании, что прежние данные целевой базы будут заменены.

```powershell
kubectl exec postgres-postgresql-0 -- sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_restore -U postgres -d test_k8s --clean --if-exists --no-owner --no-acl --role=test_k8s --exit-on-error --single-transaction /tmp/test_k8s.dump'
```

Параметр `--single-transaction` выполняет восстановление одной транзакцией:
при ошибке изменения откатываются. Если команда завершилась без сообщения об
ошибке и вернула управление PowerShell, это обычно означает успешное завершение.

### Проверка восстановленных данных

Проверьте, что пользователи перенесены:

```powershell
kubectl exec postgres-postgresql-0 -- sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" psql -U postgres -d test_k8s -c "SELECT username, is_superuser, is_staff, is_active FROM auth_user ORDER BY username;"'
```

Проверьте журнал административных действий и историю миграций:

```powershell
kubectl exec postgres-postgresql-0 -- sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" psql -U postgres -d test_k8s -c "SELECT COUNT(*) AS admin_actions FROM django_admin_log;"'
kubectl exec postgres-postgresql-0 -- sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" psql -U postgres -d test_k8s -c "SELECT app, COUNT(*) FROM django_migrations GROUP BY app ORDER BY app;"'
```

Если прежний суперпользователь присутствует в `auth_user` и у него `is_superuser = t`,
создавать его заново через `createsuperuser` не нужно.

### Проверка миграций и запуск приложения

После восстановления можно повторно выполнить миграции текущей версии приложения.
Удалите предыдущий Job с тем же именем, если он ещё существует, затем создайте его:

```powershell
kubectl delete job django-migrate --ignore-not-found
kubectl apply -f k8s/commands/django-migrate.yml
kubectl wait --for=condition=complete job/django-migrate --timeout=120s
kubectl logs job/django-migrate
```

Если миграции из текущего образа уже присутствуют в восстановленной таблице
`django_migrations`, Django сообщит `No migrations to apply`. Если в коде есть
новые миграции, они будут применены.

После успешной проверки верните Django Deployment к нужному количеству реплик
(в примере — одна реплика) и возобновите CronJob:

```powershell
kubectl scale deployment django-app --replicas=1
kubectl rollout status deployment/django-app
kubectl patch cronjob django-clearsessions --type=merge -p '{"spec":{"suspend":false}}'
kubectl get pods -l app=django-app
kubectl get cronjob django-clearsessions
```

Проверьте вход в административную панель и наличие прежних данных приложения.

После успешного переноса временную копию дампа внутри Pod можно удалить:

```powershell
kubectl exec postgres-postgresql-0 -- rm -f /tmp/test_k8s.dump
```

Локальную копию `$env:TEMP/test_k8s.dump` удаляйте только после того, как убедитесь,
что она больше не нужна как резервная копия.