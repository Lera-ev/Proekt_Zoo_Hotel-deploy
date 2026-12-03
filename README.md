# Развёртывание Zoo Hotel

В этом репозитории находятся файлы конфигурации для запуска Zoo Hotel через Docker Compose и Nginx.

## Состав репозитория

- `docker-compose.yml` — запуск приложения и Nginx;
- `nginx/nginx.conf` — обратный прокси и HTTPS;
- `certs/` — локальные SSL-сертификаты (не добавляются в Git).

Docker-образ приложения собирается в основном репозитории и публикуется в GitHub Container Registry: `ghcr.io/lera-ev/zoohotel:latest`.

## Подготовка сертификатов для локального запуска

Для локальной разработки установите mkcert и выполните из корня этого репозитория:

```powershell
mkcert -install
mkcert -cert-file certs/zoo-hotel.pem -key-file certs/zoo-hotel-key.pem zoo-hotel.localhost
```

Сертификаты и приватные ключи не загружайте в Git.

## Запуск

Убедитесь, что Docker Desktop запущен, а Docker-образ доступен вашему аккаунту. Затем выполните:

```powershell
docker compose pull
docker compose up -d
```

Откройте https://zoo-hotel.localhost.

Для остановки:

```powershell
docker compose down
```

Конфигурация рассчитана на локальный запуск с доменом `zoo-hotel.localhost`.
