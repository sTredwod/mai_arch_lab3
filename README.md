# Домашнее задание 03: Проектирование и оптимизация реляционной базы данных

Выполнил: Губенков Илья, 105 гр.

## Содержание

- [Задание](#задание)
- [Результат](#результат)
- [Вариант 15 — Библиотечный сервис](#вариант-15--библиотечный-сервис)
- [Структура проекта](#структура-проекта)
- [Схема базы данных](#схема-базы-данных)
  - [Таблица users](#таблица-users)
  - [Таблица books](#таблица-books)
  - [Таблица loans](#таблица-loans)
- [Индексы](#индексы)
- [SQL-запросы](#sql-запросы)
  - [Создание пользователя](#создание-пользователя)
  - [Поиск пользователя по логину](#поиск-пользователя-по-логину)
  - [Поиск пользователя по маске имени и фамилии](#поиск-пользователя-по-маске-имени-и-фамилии)
  - [Добавление книги](#добавление-книги)
  - [Поиск книги по названию](#поиск-книги-по-названию)
  - [Поиск книги по автору](#поиск-книги-по-автору)
  - [Создание выдачи книги](#создание-выдачи-книги)
  - [Получение списка активных выдач пользователя](#получение-списка-активных-выдач-пользователя)
  - [Возврат книги](#возврат-книги)
- [Оптимизация запросов](#оптимизация-запросов)
- [Интеграция API с PostgreSQL](#интеграция-api-с-postgresql)
- [Проверка работы](#проверка-работы)
- [Запуск](#запуск)
  - [Запуск через Docker Compose](#запуск-через-docker-compose)
  - [Проверка PostgreSQL](#проверка-postgresql)
  - [Проверка API](#проверка-api)
- [Файлы лабораторной работы](#файлы-лабораторной-работы)
- [Ограничения текущей реализации](#ограничения-текущей-реализации)
- [Вывод](#вывод)

---

## Задание

Цель работы — получить практические навыки проектирования реляционной базы данных в PostgreSQL, создания схемы БД, индексов, SQL-запросов и оптимизации выполнения запросов.

В рамках лабораторной работы требовалось:

1. Спроектировать схему реляционной базы данных для выбранного варианта.
2. Создать PostgreSQL базу данных и описать структуру таблиц в SQL.
3. Добавить тестовые данные.
4. Создать индексы для часто используемых запросов.
5. Подготовить SQL-запросы для всех операций варианта.
6. Проанализировать планы выполнения запросов с помощью `EXPLAIN`.
7. Описать оптимизацию запросов.
8. Подключить API из предыдущей лабораторной работы к PostgreSQL.
9. Подготовить Docker-совместимый запуск API и PostgreSQL.

---

## Результат

В результате выполнения лабораторной работы:

- спроектирована реляционная база данных PostgreSQL для библиотечного сервиса;
- созданы таблицы `users`, `books`, `loans`;
- добавлены ограничения `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `NOT NULL`;
- подготовлены тестовые данные минимум по 10 записей в каждой таблице;
- реализованы индексы для типовых операций поиска и выборки;
- подготовлен файл `queries.sql` с SQL-запросами для всех операций варианта;
- выполнен анализ планов выполнения запросов;
- подготовлен файл `optimization.md` с описанием оптимизаций;
- API из лабораторной работы 02 переведён с `in-memory storage` на PostgreSQL;
- сервис успешно запускается через Docker Compose вместе с PostgreSQL.

---

## Вариант 15 — Библиотечный сервис

Приложение содержит следующие основные сущности:

- Пользователь
- Книга
- Выдача книги

Реализованы следующие операции:

- создание нового пользователя;
- поиск пользователя по логину;
- поиск пользователя по маске имени и фамилии;
- добавление книги в библиотеку;
- поиск книги по названию;
- поиск книги по автору;
- создание выдачи книги пользователю;
- получение списка активных выдач пользователя;
- возврат книги.

---

## Структура проекта

Основные файлы и директории проекта:

- `src/models` — модели предметной области:
  - `User`
  - `Book`
  - `Loan`
- `src/storage` — storage-слой и userver-компонент работы с PostgreSQL
- `src/handlers` — HTTP handler-ы REST API
- `src/middlewares` — middleware для проверки Bearer token
- `configs` — конфигурация userver
- `tests` — тесты и вспомогательные сценарии проверки
- `schema.sql` — SQL-скрипт создания схемы БД
- `data.sql` — SQL-скрипт заполнения тестовыми данными
- `queries.sql` — SQL-запросы для операций варианта
- `optimization.md` — описание оптимизации и планы выполнения запросов
- `openapi.yaml` — OpenAPI спецификация REST API
- `Dockerfile`, `docker-compose.yaml` — контейнеризация API и PostgreSQL

---

## Схема базы данных

База данных состоит из трёх основных таблиц: `users`, `books`, `loans`.

### Таблица users

Хранит данные пользователей библиотеки.

Поля:

- `id` — идентификатор пользователя;
- `login` — уникальный логин;
- `password` — пароль;
- `first_name` — имя;
- `last_name` — фамилия.

Особенности:

- `login` уникален;
- текстовые поля не могут быть пустыми.

### Таблица books

Хранит данные о книгах.

Поля:

- `id` — идентификатор книги;
- `title` — название книги;
- `author` — автор книги;
- `total_copies` — общее количество экземпляров;
- `available_copies` — количество доступных экземпляров.

Особенности:

- пара `title + author` уникальна;
- `total_copies > 0`;
- `available_copies >= 0`;
- `available_copies <= total_copies`.

### Таблица loans

Хранит информацию о выдачах книг пользователям.

Поля:

- `id` — идентификатор выдачи;
- `user_id` — внешний ключ на пользователя;
- `book_id` — внешний ключ на книгу;
- `returned` — флаг возврата книги.

Особенности:

- `user_id` связан с `users(id)`;
- `book_id` связан с `books(id)`;
- активная выдача определяется как запись с `returned = FALSE`.

---

## Индексы

В схеме БД используются следующие индексы.

### Индекс по логину пользователя

Уникальность логина создаёт индекс автоматически:

```sql
UNIQUE (login)
```

Используется для:

- поиска пользователя по логину;
- регистрации пользователя;
- авторизации пользователя.

### Индексы по внешним ключам

```sql
CREATE INDEX idx_loans_user_id ON loans(user_id);
CREATE INDEX idx_loans_book_id ON loans(book_id);
```

Используются для:

- выборки выдач конкретного пользователя;
- выборки и анализа выдач конкретной книги;
- ускорения `JOIN`-операций.

### Частичный уникальный индекс для активных выдач

```sql
CREATE UNIQUE INDEX idx_loans_user_book_active_unique
    ON loans(user_id, book_id)
    WHERE returned = FALSE;
```

Используется для:

- запрета двух активных выдач одной и той же книги одному и тому же пользователю;
- ускорения получения списка активных выдач пользователя.

### Trigram-индексы для поиска по маске

```sql
CREATE INDEX idx_users_first_name_trgm
    ON users USING GIN (lower(first_name) gin_trgm_ops);

CREATE INDEX idx_users_last_name_trgm
    ON users USING GIN (lower(last_name) gin_trgm_ops);

CREATE INDEX idx_books_title_trgm
    ON books USING GIN (lower(title) gin_trgm_ops);

CREATE INDEX idx_books_author_trgm
    ON books USING GIN (lower(author) gin_trgm_ops);
```

Используются для:

- поиска пользователей по части имени или фамилии;
- поиска книг по части названия;
- поиска книг по части имени автора.

---

## SQL-запросы

Ниже приведены основные операции, реализованные в `queries.sql`.

### Создание пользователя

```sql
INSERT INTO users (login, password, first_name, last_name)
VALUES ($1, $2, $3, $4)
RETURNING id, login, first_name, last_name;
```

### Поиск пользователя по логину

```sql
SELECT id, login, first_name, last_name
FROM users
WHERE login = $1;
```

### Поиск пользователя по маске имени и фамилии

```sql
SELECT id, login, first_name, last_name
FROM users
WHERE lower(first_name) LIKE '%' || lower($1) || '%'
   OR lower(last_name) LIKE '%' || lower($1) || '%'
ORDER BY id;
```

### Добавление книги

```sql
INSERT INTO books (title, author, total_copies, available_copies)
VALUES ($1, $2, $3, $3)
RETURNING id, title, author, total_copies, available_copies;
```

### Поиск книги по названию

```sql
SELECT id, title, author, total_copies, available_copies
FROM books
WHERE lower(title) LIKE '%' || lower($1) || '%'
ORDER BY id;
```

### Поиск книги по автору

```sql
SELECT id, title, author, total_copies, available_copies
FROM books
WHERE lower(author) LIKE '%' || lower($1) || '%'
ORDER BY id;
```

### Создание выдачи книги

```sql
WITH updated_book AS (
    UPDATE books
    SET available_copies = available_copies - 1
    WHERE id = $2
      AND available_copies > 0
    RETURNING id
),
inserted_loan AS (
    INSERT INTO loans (user_id, book_id, returned)
    SELECT $1, $2, FALSE
    FROM updated_book
    RETURNING id, user_id, book_id, returned
)
SELECT *
FROM inserted_loan;
```

### Получение списка активных выдач пользователя

```sql
SELECT
    l.id AS loan_id,
    l.user_id,
    b.id AS book_id,
    b.title,
    b.author,
    l.returned
FROM loans l
JOIN books b ON b.id = l.book_id
WHERE l.user_id = $1
  AND l.returned = FALSE
ORDER BY l.id;
```

### Возврат книги

```sql
WITH updated_loan AS (
    UPDATE loans
    SET returned = TRUE
    WHERE id = $1
      AND returned = FALSE
    RETURNING id, user_id, book_id, returned
),
updated_book AS (
    UPDATE books b
    SET available_copies = available_copies + 1
    FROM updated_loan ul
    WHERE b.id = ul.book_id
      AND b.available_copies < b.total_copies
    RETURNING b.id
)
SELECT id, user_id, book_id, returned
FROM updated_loan;
```

---

## Оптимизация запросов

Для анализа производительности использовался `EXPLAIN ANALYZE`.

Были проверены три основных запроса:

1. Поиск пользователя по маске имени или фамилии.
2. Поиск книги по названию.
3. Получение списка активных выдач пользователя.

Результаты анализа показали:

- для небольших таблиц из 10 строк PostgreSQL часто выбирает `Seq Scan`, потому что полный проход по таблице дешевле индексного доступа;
- trigram-индексы добавлены обоснованно и будут полезны при росте объёма данных;
- для запроса получения списка активных выдач пользователя PostgreSQL уже использует индекс `idx_loans_user_book_active_unique`, что подтверждается планом выполнения с `Bitmap Index Scan`.

Подробный разбор приведён в файле `optimization.md`.

---

## Интеграция API с PostgreSQL

В лабораторной работе 02 сервис использовал `in-memory storage`. В рамках лабораторной работы 03 хранилище было заменено на PostgreSQL.

Что было изменено:

- в `CMakeLists.txt` добавлен компонент `postgresql`;
- в `main.cpp` зарегистрирован компонент `Postgres`;
- в `configs/static_config.yaml` добавлен `postgres-db` и отдельный `db-task-processor`;
- в `config_vars.yaml` и `config_vars.testing.yaml` добавлена строка подключения к PostgreSQL;
- `LibraryStorage` переписан с in-memory контейнеров на SQL-запросы к PostgreSQL;
- операции выдачи и возврата книги выполняются через транзакции;
- временные Bearer token по-прежнему хранятся в памяти процесса.

Таким образом, REST API из предыдущей лабораторной работы теперь работает поверх PostgreSQL.

---

## Проверка работы

В ходе проверки были успешно выполнены следующие сценарии:

- создание нового пользователя через `POST /users`;
- поиск пользователя по логину через `GET /users`;
- логин пользователя через `POST /auth/login`;
- создание новой книги через `POST /books`;
- поиск книги через `GET /books`;
- создание выдачи книги через `POST /loans`;
- получение активных выдач пользователя через `GET /loans`;
- возврат книги через `PATCH /loans/{loan_id}/return`.

Также отдельно была проверена сама база данных:

- таблицы `users`, `books`, `loans` успешно создаются;
- тестовые данные загружаются автоматически при первом запуске PostgreSQL;
- SQL-запросы из `queries.sql` корректно отрабатывают в `psql`;
- количество доступных экземпляров книги корректно уменьшается при выдаче и увеличивается при возврате.

---

## Запуск

### Запуск через Docker Compose

Сборка и запуск:

```bash
docker compose up -d --build
```

Проверка контейнеров:

```bash
docker compose ps
```

Остановка:

```bash
docker compose down
```

Полная остановка с удалением томов:

```bash
docker compose down -v --remove-orphans
```

### Проверка PostgreSQL

Проверка списка таблиц:

```bash
docker exec -it library-postgres psql -U library_user -d library_db -c "\dt"
```

Проверка количества записей:

```bash
docker exec -it library-postgres psql -U library_user -d library_db -c "SELECT COUNT(*) FROM users;"
docker exec -it library-postgres psql -U library_user -d library_db -c "SELECT COUNT(*) FROM books;"
docker exec -it library-postgres psql -U library_user -d library_db -c "SELECT COUNT(*) FROM loans;"
```

### Проверка API

Проверка health endpoint:

```bash
curl -i http://localhost:8080/ping
```

Создание пользователя:

```bash
curl -i -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{
    "login": "test.user",
    "password": "pass123",
    "first_name": "Test",
    "last_name": "User"
  }'
```

Логин и получение токена:

```bash
curl -i -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "login": "test.user",
    "password": "pass123"
  }'
```

Добавление книги:

```bash
curl -i -X POST http://localhost:8080/books \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token-11-1" \
  -d '{
    "title": "PostgreSQL Internals",
    "author": "Alex Petrov",
    "total_copies": 3
  }'
```

Создание выдачи:

```bash
curl -i -X POST http://localhost:8080/loans \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token-11-1" \
  -d '{
    "user_id": 11,
    "book_id": 11
  }'
```

Получение активных выдач пользователя:

```bash
curl -i "http://localhost:8080/loans?user_id=11"
```

Возврат книги:

```bash
curl -i -X PATCH http://localhost:8080/loans/11/return \
  -H "Authorization: Bearer token-11-1"
```

---

## Файлы лабораторной работы

В репозитории представлены следующие файлы лабораторной работы 03:

- `schema.sql`
- `data.sql`
- `queries.sql`
- `optimization.md`
- `README.md`
- `Dockerfile`
- `docker-compose.yaml`

---

## Ограничения текущей реализации

Текущая реализация имеет следующие ограничения:

- Bearer token хранится в памяти процесса и не сохраняется в PostgreSQL;
- пароли хранятся в базе в открытом виде, без хеширования;
- не реализовано разделение ролей пользователей;
- не реализовано удаление пользователей и книг;
- не реализовано партиционирование таблиц, так как для текущей предметной области и учебного объёма данных оно не требуется;
- тестовый набор данных небольшой, поэтому не все индексы используются планировщиком на практике.

---

## Вывод

В рамках лабораторной работы была спроектирована и реализована реляционная база данных PostgreSQL для библиотечного сервиса, созданного в предыдущей лабораторной работе.

Подготовлена полная SQL-часть проекта: схема БД, тестовые данные, запросы для всех операций предметной области и описание оптимизаций. Также REST API сервис на Yandex userver был успешно подключён к PostgreSQL и проверен в Docker Compose окружении.

В результате получена рабочая версия библиотечного сервиса, в которой данные пользователей, книг и выдач хранятся в PostgreSQL, а основные сценарии API успешно выполняются поверх реляционной базы данных.
