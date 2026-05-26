# Effective Mobile — DevOps Test Task

Простое веб-приложение с Nginx как reverse proxy в Docker.

## Технологии
- Python + http.server
- Nginx (alpine)
- Docker + Docker Compose

## Как запустить

```bash
# Клонировать репозиторий
git clone https://github.com/Hovhannisyan111/test.git
cd test

# Запустить
docker compose up -d --build
