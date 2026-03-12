# Аудит проекта GrateDemo (уровень разработчика)

**Дата:** 2026-03-12
**Проект:** GrateDemo — Android-приложение для просмотра и сохранения валютных курсов (RUB → USD/EUR/GBP)

---

## 1. Общая архитектура

| Компонент | Файл | Назначение |
|-----------|------|------------|
| MainActivity | `MainActivity.java` | Хост-активити, запускает StatisticActivity |
| MainFragment | `MainFragment.java` | Главный экран: отображение курсов, сохранение в БД, выбор даты |
| StatisticActivity | `StatisticActivity.java` | Хост для экрана статистики |
| StatisticFragment | `StatisticFragment.java` | Экран со списком сохранённых курсов |
| FileParser | `FileParser.java` | AsyncTask — загрузка курсов с API fixer.io |
| DBHelper | `DateBase/DBHelper.java` | SQLiteOpenHelper — создание БД |
| Contract | `DateBase/Contract.java` | Контракт ContentProvider |
| RatesContentProvider | `DateBase/RatesContentProvider.java` | ContentProvider для таблицы rates |
| Utiles | `Utiles.java` | Утилитный класс (не используется) |

---

## 2. Критические проблемы

### 2.1 Безопасность

| # | Проблема | Файл:строка | Severity |
|---|----------|-------------|----------|
| S1 | **HTTP вместо HTTPS** — запросы к API идут по незашифрованному каналу (`http://api.fixer.io/`). Данные могут быть перехвачены (MITM). | `FileParser.java:49` | CRITICAL |
| S2 | **SQL Injection в ContentProvider** — в методах `delete()` и `update()` значение `id` из URI подставляется в selection напрямую через конкатенацию строк (`"_ID = " + id`), без параметризации. | `RatesContentProvider.java:125-126, 144` | HIGH |
| S3 | **ContentProvider экспортирован без ограничений** — в манифесте нет `android:exported="false"` и нет permissions, любое приложение на устройстве может читать/писать данные. | `AndroidManifest.xml:23-24` | HIGH |
| S4 | **allowBackup="true"** — данные приложения могут быть извлечены через ADB backup. | `AndroidManifest.xml:8` | MEDIUM |

### 2.2 Стабильность и краши

| # | Проблема | Файл:строка | Severity |
|---|----------|-------------|----------|
| C1 | **NullPointerException в onPostExecute** — если сетевой запрос упал, `strJson` будет пустой строкой `""`, `new JSONObject("")` выбросит JSONException. Но если `resultJson` не инициализирован — NPE. Также `MainFragment.rateText1` и др. — static поля, которые могут быть null если фрагмент ещё не создал view. | `FileParser.java:85, 102-106` | HIGH |
| C2 | **Создание Activity через конструктор** — `main = new MainActivity()` и `StatisticActivity st = new StatisticActivity()` — Activity нельзя создавать оператором `new`, это приведёт к крашу при попытке использования. | `MainFragment.java:88, 110` | HIGH |
| C3 | **SQLiteDatabase открывается в конструкторе OnClickListener** — `dbHelper.getWritableDatabase()` вызывается при создании listener'a, а не при клике. Это может привести к ANR на main thread и утечке соединения. | `MainFragment.java:116` | HIGH |
| C4 | **Курсор и БД не закрываются при ошибке** — в `StatisticFragment.PutToList()` если между `getWritableDatabase()` и `c.close()` произойдёт исключение, ресурсы утекут. Нет try-finally. | `StatisticFragment.java:53-87` | MEDIUM |
| C5 | **getWritableDatabase() для чтения** — в `StatisticFragment` для SELECT-запроса используется `getWritableDatabase()` вместо `getReadableDatabase()`. | `StatisticFragment.java:53` | LOW |

### 2.3 Утечки памяти

| # | Проблема | Файл:строка | Severity |
|---|----------|-------------|----------|
| M1 | **Static TextView ссылки** — `rateText1`–`rateText5` объявлены как `static`, что удерживает ссылку на View (и через него на Activity) после уничтожения фрагмента. Классическая утечка Activity. | `MainFragment.java:33-37` | HIGH |
| M2 | **AsyncTask без привязки к lifecycle** — `new FileParser().execute()` запускается без учёта жизненного цикла фрагмента. При повороте экрана старый AsyncTask продолжит работу и попытается обновить уничтоженные View. | `MainFragment.java:62, 108, 172` | HIGH |
| M3 | **DBHelper не закрывается** — в MainFragment `dbHelper` создаётся, но нигде не закрывается. | `MainFragment.java:60` | MEDIUM |

---

## 3. Проблемы архитектуры и дизайна

### 3.1 Устаревший стек

| # | Проблема | Детали |
|---|----------|--------|
| A1 | **ActionBarActivity** deprecated — следует использовать `AppCompatActivity`. | `MainActivity.java:29`, `StatisticActivity.java:10` |
| A2 | **AsyncTask** deprecated (API 30) — рекомендуется `Executor` + `Handler`, `Coroutines`, или `RxJava`. | `FileParser.java:15` |
| A3 | **compileSdkVersion 22** — проект собирается под API 22 (Android 5.1, 2015 год). Текущий минимально рекомендуемый — API 34+. | `app/build.gradle:4` |
| A4 | **compile** вместо **implementation** — `compile` удалён в новых версиях Gradle. | `app/build.gradle:22-25` |

### 3.2 Нарушения паттернов

| # | Проблема | Детали |
|---|----------|--------|
| D1 | **Глобальное состояние через static поля** — дата (`year`, `month`, `day`) и TextView хранятся как static в MainFragment, что создаёт жёсткую связь между FileParser и фрагментом. | `MainFragment.java:29-37` |
| D2 | **ContentProvider не используется** — есть полноценный `RatesContentProvider` и `Contract`, но данные пишутся/читаются напрямую через `SQLiteDatabase`, минуя ContentProvider. | `MainFragment.java:87-105`, `StatisticFragment.java:53-57` |
| D3 | **Дублирование кода** — логика получения текущей даты дублируется в `MainFragment.onCreate()`, `Utiles.onCreateView()` и `DatePickerFragment.onCreateDialog()`. | Три места |
| D4 | **Мёртвый код** — класс `Utiles` нигде не используется. | `Utiles.java` |
| D5 | **Несогласованные имена** — пакет `DateBase` (вместо `database`), метод `PutToList()` (должен быть `putToList()`), переменная `sour` неясна по назначению. | Несколько файлов |

### 3.3 Несоответствие Contract и реальной схемы

| # | Проблема | Детали |
|---|----------|--------|
| X1 | **Разные таблицы** — `Contract.RatesTable.TABLE_NAME = "rates"`, а `DBHelper` создаёт таблицу `"mytable"`. ContentProvider работает с несуществующей таблицей. | `Contract.java:25`, `DBHelper.java:25` |
| X2 | **Ошибка в контракте** — `Contract.RatesTable.USD = "author"` — константа для USD содержит значение `"author"`. | `Contract.java:28` |
| X3 | **Колонки без типов** — в `CREATE TABLE` не указаны типы данных (`date`, `sour`, `usd` и т.д. — всё без типов). SQLite это допускает, но это плохая практика. | `DBHelper.java:25-31` |

---

## 4. Проблемы качества кода

| # | Проблема | Детали |
|---|----------|--------|
| Q1 | **Нет обработки ошибок сети** — при отсутствии интернета пользователь не получает никакого уведомления, приложение молча не работает. | `FileParser.java:69-72` |
| Q2 | **Hardcoded strings** — "mytable", URL API, форматирование строк в коде вместо ресурсов. | Несколько файлов |
| Q3 | **Нет тестов** — единственный тест `ApplicationTest.java` — пустой шаблон. | `app/src/androidTest/` |
| Q4 | **Нет ProGuard/R8 правил** — `minifyEnabled false` даже для release-сборки. | `app/build.gradle:15` |
| Q5 | **Файлы IDE в репозитории** — `.idea/` и `.iml` файлы не в `.gitignore`. | `.gitignore` |
| Q6 | **Опечатка в логе** — `"currentDate fale"` вместо `"fail"`. | `FileParser.java:71` |
| Q7 | **Нерелевантные импорты** — в `MainActivity` импортированы `LoaderManager`, `DatePickerDialog`, `Cursor` и другие неиспользуемые классы. | `MainActivity.java:3-22` |

---

## 5. Сводная таблица по severity

| Severity | Кол-во | Примеры |
|----------|--------|---------|
| CRITICAL | 1 | HTTP вместо HTTPS |
| HIGH | 7 | SQL Injection, static View утечки, NPE, AsyncTask lifecycle |
| MEDIUM | 3 | allowBackup, DBHelper не закрывается, ресурсы без try-finally |
| LOW | 1 | getWritableDatabase для чтения |
| Архитектура/Дизайн | 10 | Устаревший SDK, мёртвый код, несоответствие Contract/DB |
| Качество | 7 | Нет тестов, hardcode, опечатки, файлы IDE |

**Итого: 29 замечаний**

---

## 6. Приоритетные рекомендации

1. **Перейти на HTTPS** и обновить URL API (fixer.io требует ключ и HTTPS в текущих версиях)
2. **Исправить SQL Injection** — использовать параметризованные запросы в ContentProvider
3. **Убрать static поля View** — передавать данные через callback/interface или использовать ViewModel
4. **Заменить AsyncTask** на современные подходы (Kotlin Coroutines, RxJava, Executor)
5. **Привести в соответствие Contract и реальную схему БД** — или использовать ContentProvider, или удалить его
6. **Обновить targetSdkVersion** до актуального (минимум 34 для публикации в Google Play)
7. **Добавить обработку ошибок сети** с уведомлением пользователя
8. **Добавить `.idea/` и `*.iml`** в `.gitignore`
9. **Удалить мёртвый код** (`Utiles.java`)
10. **Написать юнит-тесты** хотя бы для парсинга данных и работы с БД
