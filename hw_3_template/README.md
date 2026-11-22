## Шаблон для третьего ДЗ по ИПР

Условие дз доступно по [ссылке](https://github.com/Nikfilk2030/missing_semester_hse_cs/blob/main/2026/amcs/year_1/hw_3/README.md)

6 баллов:

compose:

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: newapp2
    ports:
      - "${APP_PORT:-8080}:8000"
    environment:
      PORT: "8000"
      GREETING: "${GREETING:-Salam bratanam!}"
      STORAGE: "sqlite"
      DATA_FILE: "/data/counter.db"
    volumes:
      - counter-data:/data
    restart: unless-stopped

volumes:
  counter-data:

натсройка приветствия:
$cat .env
APP_PORT=9090
GREETING=Salam bratanam!

$ docker compose up -d --force-recreate
$ docker compose ps
будет в PORTS: 0.0.0.0:9090->8000/tcp

$ curl -fsS http://127.0.0.1:9090/
"greeting":"Salam bratanam!"

если проделать то же самое, но поменять в .env:
APP_PORT=8080
GREETING=Salam popolam!

то порт и приветсвие поменяются обратно

счетчик:
три раза напишем
$ curl -fsS -X POST http://127.0.0.1:8080/increment
в count будет 3
Удаляем контейнер: $ docker compose down
Снова создаем контейнер: $ docker up -d
Смотрим че там: $ curl -fsS http://127.0.0.1:8080/
Ого "count": 3
Значит старый контейнер удалился, а volume осталось

8 баллов.

в compose:

services:
  app:
    build: .
    container_name: newapp3
    ports:
      - "${APP_PORT:-8080}:8000"
    environment:
      STORAGE: redis
      REDIS_URL: redis://redis:6379/0
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7.4-alpine
    command: redis-server --appendonly yes --dir /data
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]

volumes:
  redis-data:
  

счетчик првоеряется как в пердыдущем пункте:
$ docker compose up -d build
$ curl -fsS -X POST http://127.0.0.1:8080/increment
$ curl -fsS -X POST http://127.0.0.1:8080/increment
$ curl -fsS -X POST http://127.0.0.1:8080/increment
$ docker compose down
$ docker compose up -d
$ curl -fsS http://127.0.0.1:8080/
ого, в "count" написано 3

проверка после остановки:
$ docker compose stop redis
$ curl -s -o /dev/null -w "healthz: %{http_code}\n" http://127.0.0.1:8080/healthz
healthz: 200
$ curl -s -o /dev/null -w "readyz: %{http_code}\n" http://127.0.0.1:8080/readyz
readyz: 200
$ curl -s -o /dev/null -w "increment: %{http_code}\n" -X POST http://127.0.0.1:8080/increment
increment: 503
Все работает

последняя проверка:
$ docker compose start redis
$ curl -fsS http://127.0.0.1:8080/ 
Вау, в count все еще 3
$ curl -fsS -X POST http://127.0.0.1:8080/increment 
а теперь 4

10 баллов(

