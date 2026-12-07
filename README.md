# Звіт з лабораторної роботи № 6

## Робота з документо-орієнтованою СКБД MongoDB у хмарному середовищі MongoDB Atlas (CRUD-операції, індексування, Explain Plan, агрегації та валідація схеми)

| Параметр | Деталі виконання |
| :--- | :--- |
| **Виконала** | Скоп'юк Олександра Іванівна, студентка групи ІПЗ-31 |
| **Середовище виконання** | MongoDB Atlas (`Cluster0`, версія 8.0.39), Data Explorer, `mongosh`, PowerShell, Git / GitHub |
| **База даних та колекції** | База `library`: основна колекція `books` (10 основних документів), колекція `authors` (10 документів) та колекція `users` |
| **Репозиторій** | `https://github.com/s1060755-star/lab06-database` |

---

## 1. Мета роботи та схема організації даних і процесів

Під час виконання шостої лабораторної роботи я поставила за мету розібратися з принципами зберігання даних у форматі BSON/JSON у документо-орієнтованій СКБД MongoDB у хмарному середовищі MongoDB Atlas, відпрацювати базові операції керування документами (CRUD) і складні пошукові запити, створити індекси різних типів, порівняти плани виконання запитів (`COLLSCAN` vs `IXSCAN`) через `Explain Plan`, попрацювати з агрегаційними конвеєрами (`$group`, `$lookup`), налаштувати валідацію схеми через `$jsonSchema` та порівняти документний і реляційний підходи.

У хмарному сервісі MongoDB Atlas у межах `Project 0` (`Cluster0`) я розгорнула базу даних `library` із колекцією `books` (10 основних документів про книги) та пов'язаними колекціями `authors` (10 документів про авторів) і `users`. Документи в колекції `books` містять поля `_id`, `title`, `author`, `publication_year`, `pages`, `isbn`, `genres` (масив жанрів), `available` (булеве значення), `borrowed_count`, `description` та `ratings` (масив оцінок), а в колекції `authors` — поля `name`, `birth_year`, `death_year`, `nationality`, `biography`, `works_count` та `awards`.

### Схема структури бази даних `library` та етапів роботи

```text
MongoDB Atlas (Cluster0, v8.0.39, AWS)
 └── База даних: library
      ├── Колекція: books (10 основних документів)
      │    ├── Поля: _id, title, author, publication_year, pages, isbn,
      │    │          genres[], available, borrowed_count, description, ratings[]
      │    └── Індекси: _id_, author_1, author_1_publication_year_-1 (COMPOUND),
      │               isbn_1 (UNIQUE), title_text_description_text (TEXT)
      ├── Колекція: authors (10 документів)
      │    └── Поля: _id, name, birth_year, death_year, nationality,
      │               biography, works_count, awards[]
      └── Колекція: users
           └── Колекція для роботи з користувачами / читачами

Хід виконання та оптимізації:
[CRUD та фільтри] ──> [Explain Plan до індексу: COLLSCAN (10 docs examined)]
                 ──> [Створення індексів: author_1, compound, unique, text]
                 ──> [Explain Plan після індексу: IXSCAN + FETCH (2 docs examined)]
                 ──> [Агрегація $group / $lookup] ──> [Валідація $jsonSchema]
```

---

## 2. Опис усіх 13 скріншотів та їх розміщення у звіті

Усі 13 скріншотів, які я завантажувала під час роботи та оформлення звіту, систематизовано та підв'язано до папки `screenshots/` у репозиторії:

1. **Скріншот 1 (`screenshots/01_github_readme_view.png`)** — перегляд звіту `README.md` у репозиторії `lab06-database` на GitHub із вказаними ПІБ, групою ІПЗ-31 та списком файлів проєкту (`queries/lab06.js`, `README.md`).
2. **Скріншот 2 (`screenshots/02_mongosh_update_delete.png`)** — виконання запитів оновлення та видалення в інтерактивній оболонці `mongosh`: `db.books.updateOne(...)` з оператором `$set` (`borrowed_count: 2`) та `db.books.deleteOne({ isbn: "978-966-00-0001-1" })`.
3. **Скріншот 3 (`screenshots/03_mongosh_prompt_exit.png`)** — робота в терміналі з `mongosh` і командами переходу в каталог проєкту (`Set-Location`), включаючи спробу виходу з багаторядкового введення `mongosh`.
4. **Скріншот 4 (`screenshots/04_vscode_report_indexes.png`)** — редагування звіту `6_mongodb.md` у VS Code із розділом про індексування (`author_1`, `author_1_publication_year_-1`, `isbn_1`, текстовий індекс), викликом `explain("executionStats")` та описом від першої особи у жіночому роді.
5. **Скріншот 5 (`screenshots/05_powershell_git_push.png`)** — робота в PowerShell у каталозі `C:\Users\Олександра\lab06-database`: перевірка `git push` та розбір шляху копіювання файлу.
6. **Скріншот 6 (`screenshots/06_git_commit_rejected.png`)** — локальний коміт `[main 03aaea2] Add Lab 06 screenshots` із файлами `01_lab06.png`–`04_lab06.png` та повідомлення GitHub `fetch first` через наявність новіших змін на віддаленій гілці `main`.
7. **Скріншот 7 (`screenshots/07_atlas_cluster0_overview.png`)** — огляд проєкту та кластера `Cluster0` у MongoDB Atlas (активний статус, безкоштовний рівень, версія 8.0.39, обсяг даних 142,51 МБ із 512 МБ, вузли AWS) і бокове меню керування.
8. **Скріншот 8 (`screenshots/08_books_11_docs.png`)** — колекція `library.books` у Data Explorer із 11 документами під час тестування додавання запису, 4 індексами та першим документом «Кобзар» (Тарас Шевченко, 1840 р., ISBN `978-966-03-4421-6`, `borrowed_count: 14`).
9. **Скріншот 9 (`screenshots/09_books_10_docs.png`)** — колекція `library.books` у базовому стані з 10 основними документами у Data Explorer (зокрема «Кобзар» та «Лісова пісня» Лесі Українки, 1911 р.).
10. **Скріншот 10 (`screenshots/10_explain_ixscan.png`)** — `Explain Plan` (`Visual Tree`) після створення індексу за автором: етапи `FETCH` та `IXSCAN` за індексом `author_1`, повернуто 2 документи, переглянуто 2 документи й 2 ключі індексу (час виконання 0 ms).
11. **Скріншот 11 (`screenshots/11_aggregation_group.png`)** — вкладка `Aggregations` зі стадією `$group` та результатами по авторах (`Showing 1 - 8 count results`: Григорій Квітка-Основ'яненко — `books_count: 2`, `total_borrowed: 22`; Леся Українка — `books_count: 1`, `total_borrowed: 19`; Іван Багряний — `books_count: 1`, `total_borrowed: 24`).
12. **Скріншот 12 (`screenshots/12_filter_ivan_franko.png`)** — фільтрація колекції `library.books` за запитом `{ "author": "Іван Франко" }`: показано 2 знайдені документи, зокрема «Каменярі» (`ObjectId('6b168c3c2b87ba17868f9a11')`, 1878 р., 64 стор., `borrowed_count: 11`).
13. **Скріншот 13 (`screenshots/13_atlas_collections_and_indexes.png`)** — зведені знімки стану колекцій та індексів у Data Explorer: `Explain Plan` без індексу (`COLLSCAN`, повернуто 2 документи, переглянуто 10 документів, 0 ключів індексу), вкладка `Indexes` (`_id_`, `author_1`, складений `author_1_publication_year_-1` з позначкою `COMPOUND`, унікальний `isbn_1` з позначкою `UNIQUE`, статус `READY`), колекція `authors` (10 документів: Тарас Шевченко, Леся Українка) та колекція `users` (`Documents 0`, `Indexes 1`).

![Скріншот 1 — Перегляд звіту на GitHub](screenshots/01_github_readme_view.png)
![Скріншот 2 — Оновлення та видалення в mongosh](screenshots/02_mongosh_update_delete.png)
![Скріншот 3 — Робота в терміналі та mongosh](screenshots/03_mongosh_prompt_exit.png)
![Скріншот 4 — Редагування звіту у VS Code](screenshots/04_vscode_report_indexes.png)
![Скріншот 5 — Робота з Git у PowerShell](screenshots/05_powershell_git_push.png)
![Скріншот 6 — Коміт скріншотів та статус push](screenshots/06_git_commit_rejected.png)
![Скріншот 7 — Огляд кластера Cluster0 у MongoDB Atlas](screenshots/07_atlas_cluster0_overview.png)
![Скріншот 8 — Колекція books у Data Explorer (11 документів)](screenshots/08_books_11_docs.png)
![Скріншот 9 — Колекція books у Data Explorer (10 документів)](screenshots/09_books_10_docs.png)
![Скріншот 10 — Explain Plan з індексом IXSCAN](screenshots/10_explain_ixscan.png)
![Скріншот 11 — Агрегація $group у Data Explorer](screenshots/11_aggregation_group.png)
![Скріншот 12 — Фільтрація за автором Іван Франко](screenshots/12_filter_ivan_franko.png)
![Скріншот 13 — Колекції authors, users та вкладка Indexes](screenshots/13_atlas_collections_and_indexes.png)

---

## 3. Код запитів, валідації та опис до кожного блоку

### 3.1. CRUD-операції та пошукові фільтри

```javascript
use("library");

// Перевірка кількості документів у колекції books
db.books.countDocuments();

// Простий пошук за рівністю значення поля
db.books.find({ author: "Іван Франко" });

// Складний запит із $and, $or, $in та $regex
db.books.find({
  $and: [
    { available: true },
    {
      $or: [
        { genres: { $in: ["поезія", "драма"] } },
        { title: { $regex: /Лісова/i } }
      ]
    }
  ]
});

// Create: додавання тестового документа
db.books.insertOne({
  title: "Тестова книга",
  author: "Тест Автор",
  isbn: "978-966-00-0001-1",
  borrowed_count: 1
});

// Update: точкове оновлення поля через оператор $set
db.books.updateOne(
  { isbn: "978-966-00-0001-1" },
  { $set: { borrowed_count: 2 } }
);

// Delete: видалення тестового документа
db.books.deleteOne({ isbn: "978-966-00-0001-1" });
```

**Опис коду:**
* `use("library")` перемикає активну базу даних на `library` у `mongosh`.
* `countDocuments()` перевіряє загальну кількість документів у колекції `books` (10 основних записів), а `find({ author: "Іван Франко" })` знаходить книги вказаного автора (2 документи).
* Складний фільтр поєднує обов'язкову умову `available: true` (`$and`) з альтернативною умовою (`$or`), яка перевіряє входження жанру до масиву `genres` (`$in`) або збіг із регулярним виразом `/Лісова/i` (пошук за підрядком без урахування регістру).
* `insertOne(...)` додає тестовий документ, `updateOne(...)` з `$set` змінює лише поле `borrowed_count` без перезапису всього документа, а `deleteOne(...)` видаляє тестовий запис після перевірки, щоб у колекції знову залишилося 10 основних документів.

### 3.2. Створення індексів та порівняння `Explain Plan`

```javascript
use("library");

// Однопольний індекс за автором
db.books.createIndex({ author: 1 });

// Складений (COMPOUND) індекс за автором і роком видання у зворотному порядку
db.books.createIndex({ author: 1, publication_year: -1 });

// Унікальний (UNIQUE) індекс за полем isbn
db.books.createIndex({ isbn: 1 }, { unique: true });

// Текстовий індекс за полями title та description
db.books.createIndex(
  { title: "text", description: "text" },
  { default_language: "none" }
);

// Перевірка плану виконання запиту через explain("executionStats")
const stats = db.books.find({ author: "Іван Франко" }).explain("executionStats");
printjson(stats.queryPlanner.winningPlan);
printjson(stats.executionStats);
```

**Опис коду:**
* `createIndex({ author: 1 })` створює однопольний індекс `author_1` для прискорення пошуку та групування за полем `author`.
* `createIndex({ author: 1, publication_year: -1 })` формує складений індекс (`COMPOUND`) `author_1_publication_year_-1` для пошуку творів автора з одночасним сортуванням від новіших видань до старіших (`-1`).
* `createIndex({ isbn: 1 }, { unique: true })` створює унікальний індекс (`UNIQUE`) `isbn_1`, який не дозволяє зберегти два документи з однаковим кодом `isbn`.
* `createIndex({ title: "text", description: "text" }, { default_language: "none" })` створює текстовий індекс для повнотекстового пошуку в назві та описі без примусового мовного стеммінгу.
* `.explain("executionStats")` демонструє перехід від повного сканування колекції (`COLLSCAN` із переглядом усіх 10 документів і 0 ключів індексу) до індексного пошуку (`IXSCAN` + `FETCH` із переглядом лише 2 документів і 2 ключів індексу).

| Показник продуктивності | Без індексу (`COLLSCAN`) | З індексом (`IXSCAN` + `FETCH`) |
| :--- | :--- | :--- |
| Стадія виконання (`Stage`) | `COLLSCAN` | `IXSCAN` (`author_1`) -> `FETCH` |
| Повернуто документів | 2 | 2 |
| Переглянуто документів (`Documents Examined`) | 10 | 2 |
| Переглянуто ключів індексу | 0 | 2 |

### 3.3. Агрегація (`$group`, `$lookup`), представлення (`View`) та валідація схеми (`$jsonSchema`)

```javascript
use("library");

// 1. Агрегація за авторами: кількість книг та загальна кількість видач
db.books.aggregate([
  {
    $group: {
      _id: "$author",
      books_count: { $sum: 1 },
      total_borrowed: { $sum: "$borrowed_count" }
    }
  },
  { $sort: { total_borrowed: -1 } }
]);

// 2. Об'єднання з колекцією authors через $lookup
db.books.aggregate([
  {
    $lookup: {
      from: "authors",
      localField: "author",
      foreignField: "name",
      as: "author_details"
    }
  },
  { $unwind: "$author_details" },
  {
    $project: {
      title: 1,
      author: 1,
      publication_year: 1,
      "author_details.birth_year": 1
    }
  }
]);

// 3. Валідація схеми через $jsonSchema
db.runCommand({
  collMod: "books",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "author", "publication_year", "available"],
      properties: {
        title: { bsonType: "string", minLength: 1, maxLength: 200 },
        author: { bsonType: "string", minLength: 1 },
        publication_year: { bsonType: "int", minimum: 1000, maximum: 2100 },
        available: { bsonType: "bool" }
      }
    }
  }
});
```

**Опис коду:**
* Стадія `$group` групує документи колекції `books` за ключем `_id: "$author"`, підраховує кількість книг кожного автора (`books_count: { $sum: 1 }`) та загальну кількість видач (`total_borrowed: { $sum: "$borrowed_count" }`), а `$sort` упорядковує результати.
* Стадія `$lookup` об'єднує документи `books` із колекцією `authors` за іменем автора, `$unwind` розгортає масив `author_details`, а `$project` залишає потрібні поля.
* Команда `collMod` із `$jsonSchema` задає обов'язкові поля (`title`, `author`, `publication_year`, `available`) та перевіряє їхні типи BSON і межі значень під час запису чи оновлення документів.

---

## 4. Порівняння реляційного (PostgreSQL) та документного (MongoDB) підходів

| Критерій порівняння | Реляційна СКБД (PostgreSQL) | Документна СКБД (MongoDB) |
| :--- | :--- | :--- |
| Модель зберігання | Нормалізовані таблиці з первинними та зовнішніми ключами | Документи у форматі BSON із вкладеними об'єктами та масивами |
| Вибірка пов'язаних даних | Потребує операцій `JOIN` між таблицями | Дані можуть зберігатися в документі або об'єднуватися через `$lookup` |
| Гнучкість схеми | Фіксована схема таблиць, зміни вимагають міграцій (`ALTER TABLE`) | Динамічна схема, контроль структури за потреби задається через `$jsonSchema` |
| Масштабування | Переважно вертикальне масштабування та реплікація | Реплікація (Replica Set) та горизонтальне масштабування (шардинг) |

---

## 5. Відповіді на контрольні запитання

### 1. У чому полягають основні відмінності між реляційними та документними базами даних?
Реляційні СКБД зберігають дані в нормалізованих таблицях із жорсткою схемою та зв'язками через ключі й `JOIN`, що добре підходить для систем зі складними транзакціями. Документні бази даних (як-от MongoDB) зберігають ієрархічні BSON-документи в колекціях із динамічною схемою, що зручно для каталогів, контенту та сервісів зі змінною структурою даних.

### 2. Що таке BSON і які його переваги над звичайним JSON?
BSON (Binary JSON) — це бінарне представлення документів у MongoDB. На відміну від текстового JSON, BSON підтримує ширший набір типів даних (`ObjectId`, `ISODate`, `Int32`, `Int64`, `Decimal128`, бінарні дані) і зберігає довжину полів, що забезпечує швидшу навігацію та обробку даних на сервері.

### 3. У чому полягає суть денормалізації в NoSQL та які її плюси й мінуси?
Денормалізація полягає у вбудовуванні пов'язаних даних (наприклад, масиву жанрів або оцінок) безпосередньо всередині документа. Перевага — швидке читання всіх даних одним запитом без `JOIN`; недолік — можливе дублювання даних і складніше масове оновлення спільних полів.

### 4. Як працює агрегаційний конвеєр (aggregation pipeline) у MongoDB?
Агрегаційний конвеєр послідовно пропускає документи через набір стадій (`$match`, `$group`, `$project`, `$sort`, `$unwind`, `$lookup`), де вихід попередньої стадії стає входом наступної для фільтрації, підрахунків і трансформації даних.

### 5. Яка різниця між `COLLSCAN` та `IXSCAN` і для чого потрібні складені та унікальні індекси?
`COLLSCAN` означає послідовне сканування всіх документів колекції (що повільно на великих даних), а `IXSCAN` — пошук за індексом, завдяки чому переглядається менше документів. Складений індекс працює за кількома полями (наприклад, фільтрація та сортування), а унікальний індекс (`unique: true`) гарантує відсутність дублікатів у вказаному полі.

### 6. У чому різниця між `updateOne`, `updateMany` та `replaceOne` і як реалізується валідація схеми?
`updateOne` змінює перший знайдений документ (зазвичай через оператори типу `$set`), `updateMany` оновлює всі документи, які відповідають фільтру, а `replaceOne` повністю замінює тіло знайденого документа на новий об'єкт (зберігаючи `_id`). Валідація схеми задається через параметр `validator` із `$jsonSchema` при створенні або зміні колекції (`collMod`).

---

## 6. Висновки

Під час виконання лабораторної роботи № 6 я попрацювала з хмарним кластером `Cluster0` у MongoDB Atlas, базою даних `library` та колекціями `books` (10 основних документів), `authors` і `users`. Я реалізувала CRUD-операції та пошукові фільтри, створила однопольний (`author_1`), складений (`author_1_publication_year_-1`), унікальний (`isbn_1`) та текстовий індекси, зафіксувала перехід у `Explain Plan` від `COLLSCAN` (10 переглянутих документів) до `IXSCAN` + `FETCH` (2 переглянуті документи та 2 ключі індексу), виконала агрегацію `$group` по авторах, описала валідацію схеми `$jsonSchema` та порівняла документний і реляційний підходи.
