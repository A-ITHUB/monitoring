# service-monitor

Java (Spring Boot) приложение для мониторинга доступности сервисов.

## Требования, которые закрывает проект
- Авторизация (пользователи в БД)
- Admin API: добавление сервисов на мониторинг (health endpoint, отдающий JSON с `{"status":"UP|DOWN"}`)
- Cron-сбор метрик доступности (каждую минуту)
- API (JSON): периоды недоступности за интервал и процент доступности за интервал
- Обработка разных причин недоступности (timeout/DNS/SSL/HTTP 4xx/5xx/invalid json и т.д.)

## Стек
- Java 17
- Spring Boot 3
- Maven
- PostgreSQL
- Flyway migrations
- Swagger UI (OpenAPI)

## Быстрый старт (без Docker)

### 1) Подготовь PostgreSQL
Создай БД (пример):

```sql
CREATE DATABASE service_monitor;
```

По умолчанию приложение ожидает:
- URL: `jdbc:postgresql://localhost:5432/service_monitor`
- user: `postgres`
- password: `postgres`

Измени это в `src/main/resources/application.yml` при необходимости.

### 2) Запуск
В корне проекта:

```bash
mvn clean spring-boot:run
```

После запуска:
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`

### 3) Тестовые пользователи
Создаются миграцией Flyway:

- **ADMIN**  
  login: `admin`  
  password: `admin123`

- **USER**  
  login: `user`  
  password: `user123`

## Примеры использования API

### Добавить сервис на мониторинг (только ADMIN)
```bash
curl -u admin:admin123 -X POST "http://localhost:8080/api/admin/apps" ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"demo\",\"healthUrl\":\"http://localhost:8081/actuator/health\",\"active\":true}"
```

### Посмотреть метрики доступности (USER или ADMIN)
```bash
curl -u user:user123 "http://localhost:8080/api/metrics/apps/1/availability?from=2025-01-01T00:00:00Z&to=2025-12-31T23:59:59Z"
```

### Получить периоды недоступности
```bash
curl -u user:user123 "http://localhost:8080/api/metrics/apps/1/outages?from=2025-01-01T00:00:00Z&to=2025-12-31T23:59:59Z"
```

## Примечания
- Мониторинг запускается по cron (по умолчанию **раз в минуту**).
- Формат health ориентирован на Spring Actuator: берётся верхнеуровневое поле `status`.
- Любая ошибка запроса/парсинга трактуется как **DOWN** и записывается с `errorType`.
