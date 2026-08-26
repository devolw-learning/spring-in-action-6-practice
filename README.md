# Spring in Action 6 — практика

Учебные приложения по книге *Spring in Action 6*: работа с данными, нереляционными хранилищами и безопасностью.

Каждый каталог — отдельное Spring Boot-приложение с собственным `pom.xml`. Для запуска перейдите в нужный каталог и выполните:

```bash
./mvnw spring-boot:run
```

Проекты используют Java 22 и Spring Boot 3.2.5. Конкретные настройки базы данных находятся в `src/main/resources/application.properties`.

## Содержание

## Глава 3: Работа с данными

### taco-cloud-jdbctemplate
Чтение и запись данных с помощью JDBC

### taco-cloud-sd-jdbc
Spring Data JDBC

### taco-cloud-sd-jpa
Хранение данных с помощью Spring Data JPA

---

## Глава 4: Работа с нереляционными данными

### taco-cloud-sd-cassandra
Репозитории в Cassandra

### taco-cloud-sd-mongodb
Определение репозиториев MongoDB

---

## Глава 5: Безопасность в Spring

### spring-cloud-cfs
Настройка аутентификации/Защита веб-запросов
