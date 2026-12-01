# Parsfilm

Учебный backend-сервис на Spring Boot. Подбирает фильмы по фильтрам через неофициальный API Кинопоиска (kinopoiskapiunofficial.tech), сохраняет их в PostgreSQL и отправляет отчёт (CSV и XML в ZIP-архиве) на почту.

## Как устроено

- `POST /api/films/report-email` принимает критерии: годы, рейтинг, жанры, страны, тип, название, сортировку и email.
- Названия жанров и стран переводятся в id API. WebClient запрашивает список фильмов, затем детали по каждому id; повторы по `kinopoiskId` отбрасываются.
- Фильмы сохраняются в PostgreSQL без дублей жанров и стран. Схема создаётся миграцией Flyway.
- Выборка из БД по тем же критериям собрана на Criteria API; жанры и страны подгружаются через LEFT JOIN FETCH.
- Отчёт: CSV и XML (Jackson) в ZIP-архиве, письмо с вложением через JavaMailSender.
- Каждый день в 15:40 планировщик берёт жанр дня из настроек и отправляет до 50 фильмов в очередь ActiveMQ; consumer собирает из них отчёт и отправляет его на почту.
- У API лимит 500 запросов в день: фильтр WebClient ведёт счётчик в таблице `request_counter` и не отправляет запросы сверх лимита.
- При старте жанры и страны из API синхронизируются в БД.

## Стек

Java 17, Spring Boot 3.5 (Web, WebFlux WebClient, Data JPA, Mail, JMS), PostgreSQL, Flyway, ActiveMQ, Jackson CSV/XML, JUnit 5, Mockito, H2.

## Запуск

1. PostgreSQL на `localhost:5432`, база `parsfilm`.
2. `docker compose up -d` поднимает ActiveMQ.
3. В `src/main/resources/application.properties` указать `kinopoisk.api.token` и почту (`spring.mail.username`, `spring.mail.password`) и адрес для отчётов `film.report.recipient`.
4. `./mvnw spring-boot:run`

## Тесты

`./mvnw test`: 25 тестов. Unit-тесты сервисов на JUnit 5 и Mockito, интеграционные тесты со Spring-контекстом на H2 (профиль `test`).
