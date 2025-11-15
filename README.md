# Express сервер: PUG/EJS + Сесії + Passport + Cookies/Theme + MongoDB Atlas (CRUD)

Проєкт об’єднує:
- **HTML** сторінки на **PUG** (Users) і **EJS** (Articles).
- **Сесії** (`express-session`), **автентифікацію** через **Passport (Local)**.
- **Cookies** для теми (light/dark/auto) та **favicon**.
- **MongoDB Atlas** для зберігання **статей** і **JSON CRUD API** під `/mongo/api/articles/*`.
- **Content negotiation**: браузеру — **HTML**, скриптам/CLI — **text/plain** (для базових текстових маршрутів).

> Порт за замовчуванням: **`3000`**.

---

## Зміст

- [Вимоги](#вимоги)
- [Встановлення](#встановлення)
- [Запуск](#запуск)
- [ENV змінні](#env-змінні)
- [Структура проєкту](#структура-проєкту)
- [Архітектура / модулі](#архітектура--модулі)
  - [`src/db/mongo.mjs`](#srcdbmongomjs)
  - `src/server.mjs`
- [HTML маршрути](#html-маршрути)
- [JSON CRUD API (MongoDB)](#json-crud-api-mongodb)
- [Статуси та помилки](#статуси-та-помилки)
- [Безпека й доступ](#безпека-й-доступ)
- [Поради й усунення проблем](#поради-й-усунення-проблем)
- [Зміни в цьому релізі](#зміни-в-цьому-релізі)

---

## Вимоги

- **Node.js 18+**  
- Обліковий запис **MongoDB Atlas** (URI кластера)
- npm або yarn

---

## Встановлення

```bash
npm i
# або встанови явно, якщо потрібно:
npm i express express-session pug ejs cookie-parser serve-favicon passport passport-local bcryptjs mongodb morgan
```

> Якщо бачиш `ERR_MODULE_NOT_FOUND: 'morgan'` — встанови `morgan`:
> ```bash
> npm i morgan
> ```

---

## Запуск

```bash
# Windows CMD приклад
set PORT=3000
set SESSION_SECRET=dev-secret
set MONGODB_URI=mongodb+srv://<user>:<pass>@cluster0.xxxxx.mongodb.net/express_app
set MONGODB_DB=express_app
set MONGODB_COLLECTION=mongoarticles

npm run dev
# або
node src/server.mjs
```

Відкрий у браузері:
- `http://localhost:3000/` — головна
- `http://localhost:3000/users` — Users (PUG)
- `http://localhost:3000/articles` — Articles (EJS, MongoDB)

---

## ENV змінні

- `PORT` — порт (за замовчуванням `3000`).
- `SESSION_SECRET` — секрет для сесій.
- `MONGODB_URI` — **обов’язково** для Mongo-функціоналу.
- `MONGODB_DB` — назва БД (за замовчуванням `express_app`).
- `MONGODB_COLLECTION` — колекція статей (за замовчуванням `mongoarticles`).
- `DELETE_MODE` — якщо `text` → DELETE повертає `200` з текстом; інакше — RESTful `204 No Content`.

---

## Структура проєкту

```
src/
├─ server.mjs
├─ db/
│  └─ mongo.mjs           # Підключення до Atlas + утиліти для ObjectId/фільтрів
├─ views/
│  ├─ pug/
│  │  ├─ layout.pug
│  │  ├─ main.pug
│  │  ├─ users-index.pug
│  │  ├─ users-show.pug
│  │  └─ users-not-found.pug
│  └─ ejs/
│     ├─ layout.ejs
│     ├─ articles-index.ejs
│     ├─ articles-show.ejs
│     └─ articles-not-found.ejs
└─ public/
   ├─ favicon.ico
   └─ css/
      └─ styles.css
```

---

## Архітектура / модулі

### `src/db/mongo.mjs`

Окремий модуль для роботи з MongoDB (без Mongoose), щоб не захаращувати `server.mjs`.

**Відповідає за:**
- **Singleton-підключення** до MongoDB Atlas через офіційний драйвер.
- Видачу хендла БД/колекції.
- **Утиліти для `_id`**:
  - `normalizeFilterIds()` — рекурсивно конвертує рядкові 24-hex `_id` у `ObjectId` (підтримує вкладені фільтри `$in/$nin/$all`).
  - `assertNoOperators()` — перевіряє, що `replacement` у `replaceOne` не містить `$операторів`.

**Експорти:**
- `connectMongo(uri, dbName)` → `db`
- `getDb()` → активна БД (або `null`)
- `getCollection(name)` → колекція (або `null`)
- `normalizeFilterIds(input)` → об’єкт/масив з конвертованими `_id`
- `assertNoOperators(doc)` → кине помилку, якщо є ключі, що починаються на `$`
- `closeMongo()` → закриває клієнт (не обов’язково для цього проєкту)

**Використання в `server.mjs`:**
```js
import {
  connectMongo,
  getCollection,
  normalizeFilterIds,
  assertNoOperators,
} from './db/mongo.mjs';

await connectMongo(process.env.MONGODB_URI, process.env.MONGODB_DB);
const col = getCollection(process.env.MONGODB_COLLECTION || 'mongoarticles');
```

> Переваги: чистий `server.mjs`, менше дублів, легше тестувати, простіше змінити БД/колекцію в одному місці.

---

## HTML маршрути

- **`/` (головна)** — `main.pug`, перемикач теми, стани логіну.
- **`/auth/*`** — логін/реєстрація/логаут через Passport (Local).
- **`/preferences/theme`** — POST; записує `theme=light|dark|auto` у cookie.
- **`/users` (PUG, in-memory)** — список і створення користувачів (HTML доступ лише для залогінених).
- **`/articles` (EJS, MongoDB)** — список і створення статей у MongoDB (HTML доступ лише для залогінених).  
  Деталі статті: `/articles/:articleId` (EJS). Якщо `_id` некоректний/відсутній — сторінка “not found”.

---

## JSON CRUD API (MongoDB)

Префікс: **`/mongo/api/articles`** — **JSON** відповіді.

### insertOne / insertMany
- `POST /mongo/api/articles/insertOne` — тіло: `{ "title": "Hello", "body": "..." }`
- `POST /mongo/api/articles/insertMany` — тіло: `{ "docs": [ {...}, {...} ] }`

### updateOne / updateMany
- `PATCH /mongo/api/articles/updateOne` — тіло: `{ filter: {...}, update: {...}, options? }`
- `PATCH /mongo/api/articles/updateMany` — тіло: `{ filter: {...}, update: {...}, options? }`

### replaceOne
- `PUT /mongo/api/articles/replaceOne` — тіло: `{ filter: {...}, replacement: {...}, options? }`  
  `replacement` — **повний документ**, **без** `$операторів`.  
  Перевіряється `assertNoOperators(replacement)` з `src/db/mongo.mjs`.

### deleteOne / deleteMany
- `DELETE /mongo/api/articles/deleteOne` — тіло: `{ filter: {...} }`
- `DELETE /mongo/api/articles/deleteMany` — тіло: `{ filter: {...} }`

### find + projection
- `POST /mongo/api/articles/find` — тіло:  
  `{ filter?, projection?, sort?, limit?, skip? }`  
  Перед виконанням `filter` пропускається через `normalizeFilterIds()` (із `src/db/mongo.mjs`) —  
  це дозволяє передавати `_id` рядком, а сервер сам конвертує в `ObjectId`.

---

## Статуси та помилки

- **HTML**: 200/404/500 (шаблони “not found” для users/articles).
- **JSON API**:  
  - 200 — успішні операції (insert/update/replace/delete/find)  
  - 400 — невалідні дані (наприклад, немає `title` у `insertOne`)  
  - 500 — помилка драйвера/серверу з деталями у `details`

---

## Безпека й доступ

- HTML `/users`, `/articles` — лише для **залогінених** (Passport/сесія).
- JSON `/mongo/api/articles/*` — за замовчуванням **відкриті**. Рекомендація: огорнути middleware-ом `req.isAuthenticated()` або ролевою перевіркою.

---

## Поради й усунення проблем

- `ERR_MODULE_NOT_FOUND ('morgan')` → `npm i morgan` або видали імпорт/виклик у `server.mjs`.
- Порожній `/articles` → перевір `MONGODB_URI` та наявність колекції `mongoarticles`.
- `_id` рядком у JSON-API → не проблема: `normalizeFilterIds()` автоматично конвертує у `ObjectId`.
- `replaceOne` з `$set` → отримаєш 400/500, бо `assertNoOperators()` блокує оператори в `replacement`.

---

## Зміни в цьому релізі

- Додано модуль **`src/db/mongo.mjs`**:
  - централізоване підключення до Atlas;
  - `normalizeFilterIds()` для безпечної роботи з `_id` у фільтрах;
  - `assertNoOperators()` для валідації `replaceOne`.
- `server.mjs` оновлено для використання **`src/db/mongo.mjs`** та додано повний **CRUD JSON API** під `/mongo/api/articles/*`.
