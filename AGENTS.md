# AGENTS.md

## Repository status

Early-stage project "sharecouting". The app is a fresh Nuxt starter (only `app/app.vue` with `<NuxtWelcome />`); no real features, tests, linter, or CI yet.

## Layout

- `/sharecouting/` — the Nuxt 4 app (the only code). Run all npm commands from this directory, not the repo root (there is no root `package.json`).
  - `app/app.vue` — root component (Nuxt 4 `app/` srcDir).
  - `nuxt.config.ts` — config (`compatibilityDate: 2025-07-15`, devtools on).
  - `public/` — static assets. `tsconfig.json` — extends generated `.nuxt` configs.
- `/отчеты/` — university lab-report documents (`.docx`/`.pdf`, Russian). Not code; do not edit or regenerate them. Useful as domain/requirements context only.
- `LICENSE` — Apache-2.0. Keep license notice conventions where required.

## Stack

Nuxt `^4.7.1`, Vue `^3.5`, vue-router `^5`, TypeScript, ESM (`"type": "module"`), npm (`package-lock.json` present — use npm, not pnpm/yarn/bun).

## Commands (run in `/sharecouting`)

- Install: `npm install` (postinstall runs `nuxt prepare`)
- Dev server: `npm run dev` (http://localhost:3000)
- Build: `npm run build`
- Static generate: `npm run generate`
- Preview build: `npm run preview`
- Lint / typecheck / tests: none configured. Typecheck would need `npx nuxt typecheck` plus the `vue-tsc` and `typescript` dev dependencies (not installed). Do not claim tests pass; say none exist.

## Conventions

- Language: the user communicates in Russian; reply in Russian. Git commit messages in the repo are in Russian, lowercase, short.
- Follow Nuxt 4 directory conventions (`app/pages`, `app/components`, `app/composables`, `server/` etc.). Rely on auto-imports; don't add manual imports for Nuxt/Vue composables.
- Use `<script setup lang="ts">` for components.
- Don't add dependencies or tooling (UI kit, Pinia, ESLint, Vitest) unless requested; when added, update the Commands section here with exact commands.
- Do not commit `node_modules`, `.nuxt`, `.output` (covered by `.gitignore`).
- Keep this file in sync with the actual manifests; it should record verified facts, not guesses.

## Предметная область (из отчётов ЛР1 и ЛР2)

Приложение создаётся по материалам двух лабораторных работ в папке `/отчеты/`. Основная суть — веб-приложение для учёта и совместного использования личных и общих вещей в закрытом круге доверия.

### Идея и проблема

Люди накапливают книги, настольные игры, спортинвентарь и другие вещи, которыми редко пользуются. Знакомым часто нужны эти вещи, но они не знают, у кого они могут быть, и не могут удобно договориться о передаче. Существующие решения либо ориентированы на коммерческую аренду, либо не поддерживают закрытый круг доверия.

**Целевая аудитория:** книголюбы, соседи по общежитию и домам, дружеские компании, небольшие сообщества.

### Ключевые пользовательские истории (US, приоритет MoSCoW)

- US-01 — владелец добавляет вещь в каталог (Must)
- US-02 — указать категорию и состояние вещи (Must)
- US-03 — арендатор ищет вещи по названию и категории (Must)
- US-04 — видеть, у кого из друзей есть нужная вещь (Must)
- US-05 — отправить запрос на вещь с датами и сообщением (Must)
- US-06 — владелец подтверждает или отклоняет запросы (Must)
- US-07 — указать дату возврата (Should)
- US-08 — получать напоминания о возврате (Should)
- US-09 — оставлять отзыв о владельце или арендаторе (Should)
- US-10 — видеть историю своих передач (Could)
- US-11 — добавлять друзей в закрытый круг (Must)
- US-12 — экспортировать список своих вещей (Could)
- US-13 — страховать вещь (Won’t)
- US-14 — выкупить вещь с согласия владельца (Won’t)
- US-15 — зарегистрироваться и войти (Must)
- US-16 — пожаловаться на недостоверное описание или отзыв (Could)
- US-17 — модератор управляет карточками вещей и профилями (Must)
- US-18 — система не позволяет сдать одну вещь дважды на одни даты, запросы встают в очередь (Must)
- US-19 — помечать вещь личной или общей (Could)
- US-20 — раскладывать вещи по категориям с дополнительными полями (Could)

### Функциональные требования (FR)

FR-01 — добавление вещи в каталог (обязательные поля: название, категория; можно прикрепить фото).
FR-02 — категории и состояние вещи, фильтр по категории < 1 сек.
FR-03 — поиск по названию и категории с частичным совпадением < 1 сек.
FR-04 — показывать вещи у друзей (имя владельца, статус вещи, обновление < 2 сек).
FR-05 — отправка запроса на вещь (вещь, желаемые даты, сообщение; уведомление владельцу; отображение статуса).
FR-06 — подтверждение/отклонение запросов владельцем (при подтверждении вещь помечается «занята»).
FR-07 — фиксация даты возврата (обязательна при подтверждении, по умолчанию равна предложенной в запросе).
FR-08 — напоминания о возврате (за 24 часа, push или email, можно отключить).
FR-09 — отзывы после завершения передачи (оценка 1–5, отображаются в профиле).
FR-10 — история передач (фильтр по дате и статусу, экспорт в CSV).
FR-11 — закрытый круг друзей (добавление по ссылке-приглашению, вещи видны только кругу, можно удалить друга).
FR-12 — экспорт каталога (CSV и JSON, < 5 сек для 1000 записей).
FR-13 — регистрация и вход (по email, пароль хранится хешированно).
FR-14 — жалобы на описание вещи или отзыв (передаются модератору, спорный контент можно скрыть).
FR-15 — модерация карточек вещей и профилей пользователей.
FR-16 — защита от двойного бронирования (конфликтующие запросы получают отказ с пояснением).
FR-17 — показывать вещи пользователя в профиле (фильтр по статусу, переход в карточку).
FR-18 — фиксация передачи и возврата вещи (отметки «передано», «возвращено»; после возврата вещь снова «доступна»).
FR-19 — различие личных и общих вещей (общая видна всему сообществу; личная — только владельцу и тем, кому открыл доступ).

### Нефункциональные требования (NFR)

- NFR-01: до 500 одновременных активных пользователей; p95 ответа API < 500 мс.
- NFR-02: защита данных (пароли bcrypt cost 12, передача по HTTPS, персональные данные не передаются третьим лицам).
- NFR-03: адаптивная вёрстка от 320 px; загрузка главной < 2 сек на 3G.
- NFR-04: ежедневные бэкапы БД, хранение копий >= 30 дней, восстановление <= 4 часов.
- NFR-05: удаление аккаунта и персональных данных по запросу пользователя (<= 30 дней).

### Структурная схема системы (ЛР2)

**Веб-интерфейс:** компонент аутентификации, профиль, настройки профиля, карточка вещи, вещи владельца, каталог вещей, социальные группы, каталог запросов, отзывы и жалобы, панель модератора.

**Серверная часть:** сервис аутентификации и авторизации, профилей, каталога вещей, поиска, запросов и передач, отзывов и жалоб, экспорта, уведомлений. Хранилища: база данных (пользователи, вещи, запросы, отзывы, жалобы), файловое хранилище (фотографии вещей, фото профиля), почтовый шлюз.

### Технологический стек (принятые решения, ADR)

- ADR-001: TypeScript, Nuxt.js, PrimeVue.
- ADR-002: PostgreSQL (расширение pg_trgm для поиска, Drizzle ORM для миграций).
- ADR-003: локальное файловое хранилище `/storage/uploads` с планом миграции на S3 через интерфейс `FileStorage`.
- ADR-004: почтовый шлюз на `nodemailer` + `maildev` для локальной разработки, интерфейс `MailTransporter`.
- ADR-005: слоистая архитектура HTTP-маршрутизатор → контроллеры (DTO) → сервисный слой → репозитории (`Repository<T>`), инъекция через DI-контейнер.

### Ключевые сущности и API контракты

**Сущности:** `Account` (пользователь), `Item` (вещь), `BorrowRequest` (запрос), `Transfer` (передача), `Review` (отзыв), `Report` (жалоба), `Friendship` (дружба), `Notification` (уведомление), `FileRef` (файл), справочники `Role`, `Category`, `ItemStatus`, `RequestStatus`, `TransferStatus`, `FriendshipStatus`, `ReportStatus`, `NotificationStatus`, `NotificationType`.

**Основные эндпоинты:**
- `POST /api/auth/register`, `login`, `logout`, `GET /api/auth/session`, смена и сброс пароля.
- `GET/POST/PATCH/DELETE /api/items`, `GET /api/categories`.
- `GET /api/search/items`, `GET /api/search/users`.
- `GET/POST/PATCH/DELETE /api/friends`.
- `POST /api/requests`, `PATCH /api/requests/:id/status`.
- `POST /api/transfers`, `POST /api/transfers/:id/return`.
- `POST /api/reviews`, `GET /api/reports`, `POST /api/reports`, `GET /api/reports/my`.
- `GET /api/export/:kind` (CSV).
- `POST /api/files` (загрузка фото).
- `GET/PATCH /api/moderation/*` (решение жалоб, скрытие карточек/отзывов, блокировка пользователей).

### Риски (из ЛР1)

Низкая вовлечённость пользователей, проблемы с приватностью данных, технические сбои при синхронизации, сложность модерации контента. Реакция: онбординг, шифрование и аудит, резервное копирование, система отзывов и рейтингов.
