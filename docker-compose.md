```yml
# 1. $ docker-compose up -d
# 2. $ docker-compose exec sentry /bin/bash
# 2.1. $ sentry upgrade

version: '2'
services:
  redis:
    restart: always
    image: redis
    volumes:
    - data_redis:/data

  postgres:
    restart: always
    image: eeacms/postgres:9.5
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DBNAME: sentry
      POSTGRES_DBUSER: sentry
      POSTGRES_DBPASS: sentry
    volumes:
    - data_postgres:/var/lib/postgresql/data

  sentry:
    restart: always
    image: atotto/my-sentry:latest
    depends_on:
     - redis
     - postgres
    links:
     - redis
     - postgres
    ports:
     - 9000:9000
    environment:
      SENTRY_SECRET_KEY: verysecret
      SENTRY_POSTGRES_HOST: postgres
      SENTRY_DB_USER: postgres
      SENTRY_DB_PASSWORD: postgres
      SENTRY_REDIS_HOST: redis
      SENTRY_GOOGLE_CLIENT_ID: client_id
      SENTRY_GOOGLE_CLIENT_SECRET: client_secret

  sentry_celery_beat:
    restart: always
    image: atotto/my-sentry:latest
    depends_on:
     - redis
     - postgres
    command: "sentry run cron"
    environment:
      SENTRY_SECRET_KEY: verysecret
      SENTRY_POSTGRES_HOST: postgres
      SENTRY_DB_USER: postgres
      SENTRY_DB_PASSWORD: postgres
      SENTRY_REDIS_HOST: redis

  sentry_celery_worker:
    restart: always
    image: atotto/my-sentry:latest
    depends_on:
     - redis
     - postgres
    command: "sentry run worker"
    environment:
      SENTRY_SECRET_KEY: verysecret
      SENTRY_POSTGRES_HOST: postgres
      SENTRY_DB_USER: postgres
      SENTRY_DB_PASSWORD: postgres
      SENTRY_REDIS_HOST: redis

volumes:
  data_postgres:
    driver: local
  data_redis:
    driver: local
```