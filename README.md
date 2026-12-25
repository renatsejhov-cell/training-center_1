# Учебный центр — платформа онлайн-записи и управления расписанием (Jmix)

Курсовая работа: **«Платформа онлайн-записи и управления расписанием учебного центра на платформе Jmix»**  
Выполнил: Шейхов Ренат Аргенович

## Стек

- Jmix 2.6.2 (Flow UI / Vaadin), Java 21, Spring Boot 3.5, Gradle
- JPA / EclipseLink + Liquibase, HSQLDB (по умолчанию; драйвер PostgreSQL подключён)
- Spring Security (роли `admin`, `manager`, `teacher`) + Spring MVC REST с токен-авторизацией

## Запуск

1. Открыть папку `training-center` в IntelliJ IDEA (JDK 21, плагин Jmix), дождаться Gradle Sync.
2. Запустить `TrainingCenterApplication` (или `./gradlew bootRun`).
3. Открыть `http://localhost:8080`.

Учётные записи (создаются автоматически при первом запуске):

| Логин | Пароль | Роль |
|---|---|---|
| `admin` | `admin` | ADMIN (полный доступ) |
| `manager` | `manager` | MANAGER (справочники, расписание, записи, оплаты, отчёты) |
| `teacher` | `teacher` | TEACHER (расписание и посещаемость) |

Демо-данные (курсы, группы, преподаватели, ученики, занятия на текущей неделе, платежи, посещаемость) создаются автоматически при первом запуске. Если нужно сбросить БД — удалить папку `.jmix/hsqldb` и перезапустить приложение.

## Разделы меню

- **Справочники:** Преподаватели, Курсы, Группы, Аудитории, Ученики
- **Расписание:** Расписание на неделю (сетка день × время), Занятия (контроль пересечений), Посещаемость
- **Операции:** Записи учеников, Абонементы, Оплаты (частичная оплата, автопересчёт статуса)
- **Отчёты:** Отчёт по посещаемости, Финансы по курсам
- **Приложение:** пользователи (роли `admin` / `manager` / `teacher` разграничивают меню и экраны)

## REST API

При старте в консоль выводится демо-токен для `manager`. Токен можно получить и самостоятельно:

```bash
curl -X POST http://localhost:8080/api/mobile/auth/token \
  -H "Content-Type: application/json" \
  -d '{"username":"manager","password":"manager"}'
```

Затем передавайте `Authorization: Bearer <ТОКЕН>`:

- `GET /api/mobile/courses` — курсы и свободные места
- `GET /api/mobile/groups` и `GET /api/mobile/groups/{id}/free-seats` — группы и свободные места
- `GET /api/mobile/lessons`, `GET /api/mobile/students`, `GET /api/mobile/enrollments`
- `POST /api/mobile/enrollments` — запись ученика с проверкой мест и дублей
- `GET/POST /api/rest/entities/{entity}`, `GET/PUT/DELETE /api/rest/entities/{entity}/{id}` — generic CRUD (10 сущностей)

Подробный контракт, ER-диаграмма, диаграмма классов, руководство пользователя и пояснительная записка — в папке `docs/`, особенно `docs/10-explanatory-note.md`.
