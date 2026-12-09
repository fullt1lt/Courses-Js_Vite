# Лекция 13. Модули в JavaScript: import, export и структура проекта

![](./images/modules.jpg)

## Цели лекции

После лекции вы сможете:

- объяснить, зачем JavaScript-приложению нужны модули;
- подключить entry point через `type="module"`;
- использовать именованные export и import;
- понимать разницу между named и default export;
- правильно составлять относительные пути;
- объяснить, как браузер строит граф зависимостей;
- запускать нативные модули через локальный HTTP-сервер;
- разделять получение данных, DOM и запуск приложения;
- выбирать понятные границы модулей;
- читать минимальную и расширенную структуру frontend-проекта;
- подготовить проект к Vite, роутеру и переводам.

## От работающего приложения к структуре

В лекции 12 мы создали приложения, которые:

- отправляют HTTP-запросы;
- проверяют `response.ok`;
- получают JSON;
- создают карточки;
- показывают loading и error;
- обрабатывают действия пользователя.

Пока весь JavaScript находится в одном файле, приложение может выглядеть так:

```text
main.js
├── API_URL
├── getRecipes()
├── createRecipeCard()
├── renderRecipes()
├── setStatus()
├── handleSearchSubmit()
└── addEventListener()
```

Такой файл работает. Проблема не в том, что код неправильный.

Проблема появляется, когда приложение растёт:

- добавляется поиск;
- появляется загрузка по ID;
- добавляется избранное;
- становится больше карточек;
- появляются несколько страниц;
- подключаются переводы;
- появляется роутер;
- добавляются настройки пользователя.

Один файл начинает выполнять слишком много разных задач.

Например, внутри одного `main.js` одновременно находятся:

```text
работа с API
создание DOM-элементов
рендер списка
обработка формы
управление статусом
работа с localStorage
настройка переводов
```

Чтобы изменить карточку, разработчику приходится читать код запросов. Чтобы изменить endpoint, приходится искать его рядом с DOM. Чем больше файл, тем сложнее понять, какая часть за что отвечает.

Модули решают эту проблему:

```text
одна большая программа
-> несколько файлов с понятной ответственностью
-> явные связи через import и export
```

Главная мысль:

> Модули нужны не для увеличения количества файлов. Они нужны, чтобы разные части приложения имели понятные границы и явно зависели друг от друга.

## Что такое модуль

Модуль - это JavaScript-файл со своей областью видимости, который может:

- экспортировать функции, переменные, классы или объекты;
- импортировать экспортированные значения из других модулей.

Обычный JavaScript-файл и модуль используют один язык. Отличается режим выполнения и способ связи с другими файлами.

Представим два файла:

```text
recipesApi.js
main.js
```

Файл `recipesApi.js` получает рецепты. Файл `main.js` запускает приложение.

Чтобы `main.js` мог вызвать функцию из `recipesApi.js`, нужно создать явную связь:

```text
recipesApi.js
-> export getRecipes
-> import getRecipes
-> main.js
```

Без export функция остаётся внутренней частью своего модуля.

## Почему недостаточно нескольких обычных script

Можно подключить несколько обычных файлов:

```html
<script src="./js/api.js"></script>
<script src="./js/cards.js"></script>
<script src="./js/main.js"></script>
```

Но тогда возникают проблемы:

- порядок подключения становится критичным;
- файлы используют общую глобальную область;
- одинаковые имена могут конфликтовать;
- не видно, какой файл от какого зависит;
- HTML приходится обновлять при добавлении каждого скрипта.

Например, `main.js` использует `getRecipes()`, но из самого файла не видно, где функция была объявлена. Разработчику нужно искать её по всему проекту и проверять порядок тегов `<script>`.

С модулями зависимость находится прямо в коде:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

Теперь видно:

- что используется;
- откуда это импортировано;
- какой файл является зависимостью.

## Как подключить модуль

В HTML подключается только главный файл:

```html
<script type="module" src="./js/main.js"></script>
```

`main.js` называется entry point.

Entry point - это файл, с которого браузер начинает загрузку JavaScript-приложения.

Остальные файлы не нужно подключать отдельными тегами `<script>`. Браузер найдёт их через import.

```text
index.html
-> main.js
-> imports
-> остальные модули
```

## Что меняет `type="module"`

### Собственная область видимости

Переменные модуля не становятся глобальными автоматически.

```javascript
// config.js
const API_URL =
  "https://dummyjson.com/recipes";
```

Другой модуль не увидит `API_URL`, пока значение явно не экспортировано.

Это уменьшает вероятность конфликтов имён.

### Строгий режим

Модули автоматически работают в strict mode. Не нужно добавлять:

```javascript
"use strict";
```

Например, случайное присваивание необъявленной переменной приведёт к ошибке:

```javascript
message = "Hello";
```

### Выполнение после разбора HTML

Модульный скрипт по поведению похож на `defer`. Браузер сначала разбирает HTML, а затем выполняет модуль.

Поэтому DOM-элементы, расположенные выше закрывающего `body`, обычно уже существуют к моменту выполнения `main.js`.

### Отложенная загрузка зависимостей

Браузер читает import, загружает зависимости и выполняет их в правильном порядке.

Разработчику не нужно вручную управлять порядком множества тегов `<script>`.

## Граф зависимостей

Модуль может импортировать другой модуль. Тот модуль может импортировать следующий. Так появляется граф зависимостей.

Для Recipe Explorer:

```text
main.js
├── api/recipesApi.js
├── ui/renderRecipes.js
│   └── components/createRecipeCard.js
└── ui/status.js
```

`main.js` зависит от API, рендера и статуса.

`renderRecipes.js` зависит от функции создания одной карточки.

`recipesApi.js` ничего не знает о DOM.

`createRecipeCard.js` ничего не знает о fetch.

Браузер начинает с `main.js`, читает import и загружает все необходимые файлы.

## Модуль выполняется один раз

Если один модуль импортирован в нескольких местах, браузер не выполняет его заново для каждого import.

Например:

```javascript
// logger.js
console.log("Logger module executed");

export function logMessage(message) {
  console.log(message);
}
```

Два файла импортируют один модуль:

```javascript
// first.js
import {
  logMessage,
} from "./logger.js";

logMessage("First");
```

```javascript
// second.js
import {
  logMessage,
} from "./logger.js";

logMessage("Second");
```

Строка:

```text
Logger module executed
```

будет выведена один раз для одного загруженного экземпляра модуля. Это важно для модулей конфигурации, состояния и инициализации.

## `export`: что модуль отдаёт наружу

По умолчанию объявления внутри модуля закрыты для других файлов.

`export` создаёт публичную часть модуля. Публичной должна быть только та часть, которая действительно нужна другим модулям.

## Именованный export

Именованный export сохраняет имя экспортируемой сущности.

### Export при объявлении

```javascript
// api/recipesApi.js
export async function getRecipes(query) {
  console.log(query);

  return [];
}
```

Имя экспорта:

```text
getRecipes
```

Импортировать его нужно под тем же именем.

### Несколько export

Один модуль может иметь несколько именованных экспортов:

```javascript
// api/recipesApi.js
export async function getRecipes(query) {
  console.log(query);

  return [];
}

export async function getRecipeById(id) {
  console.log(id);

  return null;
}
```

### Export в конце файла

Функции можно сначала объявить, а затем экспортировать:

```javascript
// api/recipesApi.js
async function getRecipes(query) {
  console.log(query);

  return [];
}

async function getRecipeById(id) {
  console.log(id);

  return null;
}

export {
  getRecipes,
  getRecipeById,
};
```

Оба варианта работают одинаково. Первый вариант сразу показывает, что функция является публичной.

Второй собирает все export в одном месте.

### Export константы

```javascript
// config/constants.js
export const API_URL =
  "https://dummyjson.com";

export const RECIPES_LIMIT = 6;
```

### Export с переименованием

```javascript
function createCard(recipe) {
  console.log(recipe);
}

export {
  createCard as createRecipeCard,
};
```

Другие модули будут видеть имя:

```text
createRecipeCard
```

Переименование полезно, но не нужно использовать его без причины. Одинаковые понятные имена упрощают чтение проекта.

## Named export как основной вариант курса

В учебном проекте будем чаще использовать именованные export:

```javascript
export function createRecipeCard() {}
```

Преимущества:

- импорт использует настоящее имя;
- редактор легче подсказывает export;
- переименование заметно во всех import;
- из файла можно экспортировать несколько связанных функций;
- проще искать использование функции по проекту.

## Default export

Default export обозначает одну главную экспортируемую сущность модуля.

```javascript
// components/createRecipeCard.js
export default function createRecipeCard(recipe) {
  console.log(recipe);
}
```

В одном модуле может быть только один default export.

Импорт не использует фигурные скобки:

```javascript
import createRecipeCard
  from "./components/createRecipeCard.js";
```

Имя default import можно выбрать самостоятельно:

```javascript
import makeCard
  from "./components/createRecipeCard.js";
```

Оба import получают одну функцию.

Это одновременно удобно и может усложнить поиск, потому что один экспорт в разных файлах может получить разные имена.

Поэтому в основном проекте лекции используем named export. Default export нужно знать, чтобы читать чужой код и документацию.

## Разница named и default

| Named export                                              | Default export                                                 |
| --------------------------------------------------------- | -------------------------------------------------------------- |
| Экспортов может быть несколько | Только один в модуле                          |
| Import использует `{}`                        | Import без `{}`                                           |
| Имя обычно совпадает                    | Имя import можно выбрать                        |
| Удобен для набора функций           | Удобен для одной главной сущности |

Примеры:

```javascript
import {
  getRecipes,
  getRecipeById,
} from "./api/recipesApi.js";
```

```javascript
import createRecipeCard
  from "./components/createRecipeCard.js";
```

## `import`: что модуль получает

Import позволяет использовать публичные export другого модуля.

Import declaration находится на верхнем уровне модуля. Его нельзя поместить внутрь обычной функции или условия.

Правильно:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";

async function run() {
  const recipes = await getRecipes("pizza");

  console.log(recipes);
}
```

Неправильно:

```javascript
async function run() {
  // Неправильно: static import нельзя
  // поместить внутрь функции.
  // import { getRecipes } from "./api/recipesApi.js";
}
```

Для динамической загрузки существует отдельный синтаксис `import()`, но он не входит в основную тему этой лекции.

## Именованный import

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

Фигурные скобки обязательны для named export.

Имя должно существовать в экспортирующем модуле.

Если модуль экспортирует:

```javascript
export function getRecipes() {}
```

такой import неправильный:

```javascript
import {
  loadRecipes,
} from "./api/recipesApi.js";
```

Браузер сообщит, что модуль не предоставляет export с именем `loadRecipes`.

## Import с переименованием

```javascript
import {
  getRecipes as loadRecipes,
} from "./api/recipesApi.js";

loadRecipes("pizza");
```

Внутри текущего файла используется имя `loadRecipes`. Исходный модуль продолжает экспортировать `getRecipes`. Переименование полезно при конфликте имён.

## Namespace import

Можно импортировать все именованные export как объект:

```javascript
import * as recipesApi
  from "./api/recipesApi.js";

recipesApi.getRecipes("pizza");
recipesApi.getRecipeById(1);
```

Такой вариант встречается в проектах, но не следует использовать его автоматически.

Явный import показывает зависимости точнее:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

## Комбинированный import

Если модуль содержит default и named export:

```javascript
// module.js
export default function mainAction() {
  console.log("Main action");
}

export const version = "1.0";
```

Импортировать их можно одной строкой:

```javascript
import mainAction, {
  version,
} from "./module.js";

mainAction();
console.log(version);
```

Такой синтаксис полезно уметь читать. В собственных небольших модулях лучше не смешивать стили без необходимости.

## Относительные пути

Браузеру нужен точный путь к файлу.

Основные обозначения:

```text
./   текущая папка
../  папка выше
/    путь от корня сайта
```

Структура:

```text
js/
├── main.js
├── api/
│   └── recipesApi.js
├── components/
│   └── createRecipeCard.js
└── ui/
    └── renderRecipes.js
```

Import из `main.js`:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

`./` означает:

> Начать поиск рядом с `main.js`.

Import из `ui/renderRecipes.js`:

```javascript
import {
  createRecipeCard,
} from "../components/createRecipeCard.js";
```

`../` означает:

> Подняться из папки `ui` в папку `js`, затем открыть `components`.

## Путь считается от импортирующего файла

Это одно из главных правил.

Путь считается не от `index.html`, а от файла, где написан import.

```text
js/ui/renderRecipes.js
```

В этом файле:

```javascript
import {
  createRecipeCard,
} from "../components/createRecipeCard.js";
```

Браузер начинает расчёт от:

```text
js/ui/
```

После `../` получается:

```text
js/
```

Затем добавляется:

```text
components/createRecipeCard.js
```

## Расширение `.js`

В нативных браузерных модулях указывайте полное имя файла:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

Не нужно рассчитывать, что браузер самостоятельно добавит расширение:

```javascript
import {
  getRecipes,
} from "./api/recipesApi";
```

В следующей лекции Vite сможет обрабатывать некоторые пути удобнее, но для понимания нативных модулей используем явное `.js`.

## Регистр символов

На некоторых системах имена могут отличаться по регистру:

```text
ProductCard.js
productCard.js
```

Import должен точно совпадать с именем файла. Код может случайно работать на одной операционной системе и сломаться после публикации на сервере. Выберите один стиль названий и соблюдайте его во всём проекте.

В этой лекции используем:

```text
createRecipeCard.js
renderRecipes.js
recipesApi.js
```

## Bare specifier

Такой import содержит имя пакета без относительного пути:

```javascript
import axios from "axios";
```

Обычный браузер без дополнительных настроек не знает, где находится пакет `axios`.

Для bare specifier нужен:

- bundler;
- Vite;
- import map;
- другой инструмент разрешения модулей.

В следующей лекции мы установим зависимости через npm и запустим проект через Vite.

Пока импортируем собственные файлы по относительным путям.

## Модули нужно запускать через HTTP

Если открыть HTML двойным кликом, адрес будет начинаться с:

```text
file:///
```

Нативные import могут не загрузиться из-за ограничений безопасности браузера.

Запускайте проект через локальный HTTP-сервер.

Например, через расширение Live Server:

```text
http://127.0.0.1:5500
```

или:

```text
http://localhost:5500
```

В DevTools можно проверить Network. Каждый импортируемый модуль будет отдельным запросом.

В следующей лекции эту задачу возьмёт на себя dev server Vite.

## Побочные эффекты модуля

Код на верхнем уровне выполняется сразу при первом импорте.

```javascript
// analytics.js
console.log("Analytics initialized");

export function trackEvent(name) {
  console.log(name);
}
```

Даже если импортировать только `trackEvent`, строка инициализации выполнится.Это называется side effect. Side effect не всегда плох. Например, модуль может один раз настроить переводы. Но скрытые действия усложняют проект. Предпочтительно, чтобы обычный модуль экспортировал функции:

```javascript
export function initAnalytics() {
  console.log("Analytics initialized");
}
```

А запуск происходил явно:

```javascript
import {
  initAnalytics,
} from "./analytics.js";

initAnalytics();
```

Так легче понять, когда начинается действие.

## Циклические зависимости

Циклическая зависимость появляется, когда два модуля импортируют друг друга:

```text
moduleA.js
-> imports moduleB.js
-> imports moduleA.js
```

Браузер умеет строить такой граф, но значения могут оказаться недоступны в ожидаемый момент, а структуру становится сложно понимать.

Частая причина цикла:

- API импортирует UI;
- UI импортирует API.

Правильнее организовать поток через `main.js`:

```text
api -> возвращает данные
ui  -> отображает данные
main -> вызывает api и передаёт результат в ui
```

API и UI не должны импортировать друг друга.

## Как выбирать границы модуля

Не существует правила:

```text
одна функция -> один файл
```

Иногда один файл с тремя связанными функциями понятнее трёх файлов.

Полезный вопрос:

> За какую одну понятную ответственность отвечает этот модуль?

Хорошие примеры:

```text
recipesApi.js       получает рецепты
createRecipeCard.js создаёт карточку
renderRecipes.js    отображает список
status.js           обновляет статус
main.js             связывает приложение
```

Плохие признаки:

- файл называется `helpers.js`, но содержит 40 несвязанных функций;
- API-файл изменяет DOM;
- компонент самостоятельно отправляет сетевой запрос;
- один модуль импортирует почти весь проект;
- для каждой строки создан отдельный файл.

Модуль должен иметь понятное назначение, а не минимальный размер.

## Минимальная структура текущего проекта

Для сегодняшнего Recipe Explorer достаточно:

```text
project/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── main.js
    ├── api/
    │   └── recipesApi.js
    ├── components/
    │   └── createRecipeCard.js
    └── ui/
        ├── renderRecipes.js
        └── status.js
```

Здесь пять JavaScript-файлов.

Каждый файл появляется потому, что у него есть реальная задача.

## Полная структура будущего SPA

В дальнейшем приложение станет больше. Появятся страницы, роутер, переводы, хранилище и конфигурация.

Структура может выглядеть так:

```text
src/
├── main.js
│
├── app/
│   ├── initApp.js
│   ├── router.js
│   └── state.js
│
├── api/
│   ├── productsApi.js
│   └── recipesApi.js
│
├── components/
│   ├── Header.js
│   ├── ProductCard.js
│   ├── RecipeCard.js
│   └── LanguageSwitcher.js
│
├── pages/
│   ├── CatalogPage.js
│   ├── ProductPage.js
│   ├── FavoritesPage.js
│   └── NotFoundPage.js
│
├── ui/
│   ├── renderProducts.js
│   ├── status.js
│   └── loader.js
│
├── storage/
│   └── favorites.js
│
├── i18n/
│   └── index.js
│
├── utils/
│   ├── formatPrice.js
│   └── debounce.js
│
└── config/
    └── constants.js
```

Это не обязательная структура для каждого проекта. Это карта возможного роста приложения.

Не нужно создавать все папки заранее. Папка появляется, когда у проекта появляется соответствующая ответственность.

## Назначение папок будущего проекта

### `app/`

Связывает приложение целиком.

Здесь могут находиться:

- инициализация;
- роутер;
- общее состояние;
- глобальные настройки запуска.

`main.js` может вызвать:

```javascript
import {
  initApp,
} from "./app/initApp.js";

initApp();
```

### `api/`

Содержит сетевые функции:

```text
getProducts()
getProductById()
searchRecipes()
createOrder()
```

API-модуль:

- знает URL;
- выполняет fetch или Axios;
- проверяет ответ;
- возвращает данные;
- не изменяет DOM.

### `components/`

Содержит переиспользуемые части интерфейса:

```text
Header
ProductCard
RecipeCard
LanguageSwitcher
Modal
```

Компонент можно использовать на нескольких страницах.

### `pages/`

Содержит крупные части интерфейса, связанные с маршрутами:

```text
/catalog
/product/1
/favorites
```

Например:

```text
CatalogPage
├── Header
├── SearchForm
├── ProductCard
└── Pagination
```

В лекции 13 роутера ещё нет. Папка `pages/` показывает будущую структуру. Реально использовать страницы начнём при создании SPA.

### `ui/`

Содержит небольшие функции отображения:

```text
setStatus()
showLoader()
renderProducts()
createEmptyState()
```

В разных проектах часть этих функций может находиться в `components/`. Важно не название папки, а понятная ответственность.

### `storage/`

Изолирует работу с хранилищем браузера:

```text
getFavorites()
saveFavorites()
removeFavorite()
```

Остальные модули не должны повторять работу с `localStorage` в разных местах.

### `i18n/`

Содержит настройку переводов:

- инициализацию библиотеки;
- список языков;
- смену языка;
- загрузку словарей.

Эта папка станет обязательной в SPA-костяке.

### `utils/`

Хранит небольшие универсальные функции:

```text
formatPrice()
formatDate()
debounce()
```

`utils` не должна превращаться в папку для всего, чему не нашли место.

### `config/`

Хранит настройки и константы:

```text
API_URL
PRODUCTS_LIMIT
DEFAULT_LANGUAGE
```

### `handlers/`

Некоторые проекты создают отдельную папку для больших обработчиков событий:

```text
catalogHandlers.js
formHandlers.js
```

Эта папка не обязательна.

В небольшом приложении обработчик может находиться в `main.js`, компоненте или странице.

Создавайте `handlers/`, когда обработчики стали большими или повторяются.

## `js/` и `src/`

До Vite код может находиться в папке:

```text
js/
```

После подключения Vite исходный код обычно находится в:

```text
src/
```

Название папки не делает код модульным.

Модульность создают:

```text
type="module"
import
export
```

`src` является организационной договорённостью проекта и инструментов сборки.

## Пошаговый рефакторинг Recipe Explorer

Теперь разделим рабочий проект лекции 12.

Начальная логика:

```text
main.js
├── getRecipes()
├── createRecipeCard()
├── renderRecipes()
├── setStatus()
└── handleSearchSubmit()
```

После рефакторинга:

```text
js/
├── main.js
├── api/
│   └── recipesApi.js
├── components/
│   └── createRecipeCard.js
└── ui/
    ├── renderRecipes.js
    └── status.js
```

## Модуль API

Файл:

```text
js/api/recipesApi.js
```

Код:

```javascript
const API_URL =
  "https://dummyjson.com/recipes/search";

export async function getRecipes(query) {
  const params = new URLSearchParams({
    q: query,
    limit: "6",
    delay: "1000",
  });

  const response = await fetch(
    `${API_URL}?${params}`
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  const data = await response.json();

  return data.recipes;
}
```

Этот модуль:

- знает endpoint;
- отправляет запрос;
- проверяет HTTP-статус;
- читает JSON;
- возвращает массив;
- не знает о DOM.

## Модуль карточки

Файл:

```text
js/components/createRecipeCard.js
```

Код:

```javascript
export function createRecipeCard(recipe) {
  const article = document.createElement("article");
  const image = document.createElement("img");
  const title = document.createElement("h2");
  const cuisine = document.createElement("p");
  const difficulty = document.createElement("p");
  const rating = document.createElement("p");

  article.classList.add("recipe-card");

  image.src = recipe.image;
  image.alt = recipe.name;

  title.textContent = recipe.name;
  cuisine.textContent =
    `Cuisine: ${recipe.cuisine}`;
  difficulty.textContent =
    `Difficulty: ${recipe.difficulty}`;
  rating.textContent =
    `Rating: ${recipe.rating}`;

  article.append(
    image,
    title,
    cuisine,
    difficulty,
    rating
  );

  return article;
}
```

Модуль создаёт одну карточку и не отправляет запросы.

## Модуль рендера

Файл:

```text
js/ui/renderRecipes.js
```

Код:

```javascript
import {
  createRecipeCard,
} from "../components/createRecipeCard.js";

export function renderRecipes(
  recipes,
  container
) {
  const cards = recipes.map(function (recipe) {
    return createRecipeCard(recipe);
  });

  container.replaceChildren(...cards);
}

export function clearRecipes(container) {
  container.replaceChildren();
}
```

Этот модуль зависит от компонента карточки.

Он не знает, откуда пришли данные.

## Модуль статуса

Файл:

```text
js/ui/status.js
```

Код:

```javascript
export function setStatus(
  element,
  message
) {
  element.textContent = message;
}
```

Функция получает DOM-элемент аргументом. Модуль не ищет конкретный ID самостоятельно, поэтому его можно использовать с разными статусами.

## Entry point

Файл:

```text
js/main.js
```

Код:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";

import {
  clearRecipes,
  renderRecipes,
} from "./ui/renderRecipes.js";

import {
  setStatus,
} from "./ui/status.js";

const searchForm =
  document.querySelector("#search-form");

const searchInput =
  document.querySelector("#search-input");

const searchButton =
  document.querySelector("#search-button");

const statusElement =
  document.querySelector("#recipes-status");

const recipesElement =
  document.querySelector("#recipes-list");

async function handleSearchSubmit(event) {
  event.preventDefault();

  searchButton.disabled = true;
  setStatus(statusElement, "Loading...");
  clearRecipes(recipesElement);

  try {
    const query = searchInput.value.trim();
    const recipes = await getRecipes(query);

    if (recipes.length === 0) {
      setStatus(statusElement, "Nothing found");
      return;
    }

    renderRecipes(recipes, recipesElement);
    setStatus(statusElement, "");
  } catch (error) {
    setStatus(
      statusElement,
      `Error: ${error.message}`
    );
  } finally {
    searchButton.disabled = false;
  }
}

searchForm.addEventListener(
  "submit",
  handleSearchSubmit
);
```

`main.js`:

- получает DOM-элементы;
- реагирует на событие;
- вызывает API;
- передаёт данные в UI;
- связывает модули.

Он не содержит реализацию HTTP-запроса и разметку карточки.

## Почему это разделение работает

Поток данных остаётся последовательным:

```text
submit
-> main.js
-> getRecipes()
-> массив recipes
-> renderRecipes()
-> createRecipeCard()
-> DOM
```

Ошибка идёт обратно:

```text
recipesApi.js throws Error
-> main.js catch
-> setStatus()
```

Модули не работают хаотично. `main.js` управляет сценарием и передаёт данные между частями приложения.

## Что не нужно выносить

Не обязательно создавать отдельный модуль для:

```javascript
const query = searchInput.value.trim();
```

Не обязательно создавать папку для одного обработчика.

Не нужно создавать пустые `pages`, `storage` и `i18n`, если проект пока их не использует.

Мы показываем будущую структуру, но реализуем только существующие ответственности.

## Частые ошибки

### 1. Забыть `type="module"`

Без него браузер не понимает import и export.

### 2. Запустить проект через `file:///`

Используйте локальный HTTP-сервер.

### 3. Забыть `./` или `../`

Неправильно:

```javascript
import {
  getRecipes,
} from "api/recipesApi.js";
```

Для нативного модуля это bare specifier.

### 4. Забыть `.js`

```javascript
import {
  getRecipes,
} from "./api/recipesApi";
```

Указывайте точное имя файла.

### 5. Перепутать named и default

Named export:

```javascript
export function getRecipes() {}
```

Named import:

```javascript
import {
  getRecipes,
} from "./api/recipesApi.js";
```

Default export:

```javascript
export default function getRecipes() {}
```

Default import:

```javascript
import getRecipes
  from "./api/recipesApi.js";
```

### 6. Ошибиться в регистре

```text
CreateRecipeCard.js
createRecipeCard.js
```

Это могут быть разные файлы.

### 7. Создать циклическую зависимость

API не должен импортировать UI, если UI уже зависит от API через main.

### 8. Выполнять скрытые действия при import

Импорт компонента не должен неожиданно очищать страницу или отправлять запрос.

### 9. Смешать API и DOM

Плохо:

```javascript
export async function getRecipes() {
  const response = await fetch("...");
  const data = await response.json();

  document
    .querySelector("#recipes-list")
    .textContent = data.recipes.length;

  return data.recipes;
}
```

API-функция должна только вернуть данные.

### 10. Создать слишком много файлов

Модульность не измеряется количеством файлов. Структура должна помогать читать код.

## Заключение

Модульная система JavaScript делает связи между файлами явными.

Основной путь:

```text
index.html
-> type="module"
-> main.js
-> import
-> зависимости
```

Основные правила:

- модуль имеет свою область видимости;
- наружу доступны только export;
- named import использует фигурные скобки;
- default import не использует фигурные скобки;
- путь считается от импортирующего файла;
- для нативных модулей указывают `.js`;
- проект запускают через HTTP;
- модуль выполняется один раз;
- API не должен работать с DOM;
- main связывает независимые части приложения.

Полная SPA-структура нужна как направление развития. Но папки создаются тогда, когда для них появляется реальная ответственность.

В следующей лекции мы подключим npm и Vite. После этого исходный код переедет в `src/`, появятся зависимости из `node_modules`, а dev server будет автоматически обрабатывать модули.

## Чек-лист после лекции

После лекции вы должны уметь:

- подключить `main.js` через `type="module"`;
- создать named export;
- создать default export;
- импортировать оба вида export;
- построить относительный путь;
- объяснить `./` и `../`;
- указать расширение `.js`;
- запустить проект через Live Server;
- найти ошибку импорта в DevTools;
- объяснить граф зависимостей;
- разделить API и DOM;
- объяснить назначение `components`, `pages`, `api`, `storage`, `i18n`, `utils`, `config` и `app`;
- собрать Recipe Explorer из нескольких модулей.

## Практика

На практике разделите рабочий Recipe Explorer из лекции 12 на модули.

Новых функций в приложение добавлять не нужно. После рефакторинга поиск должен работать так же, как до него.

### Итоговая структура

```text
project/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── main.js
    ├── api/
    │   └── recipesApi.js
    ├── components/
    │   └── createRecipeCard.js
    └── ui/
        ├── renderRecipes.js
        └── status.js
```

### Задача 1. Подключить entry point

В `index.html` оставьте один JavaScript-файл:

```html
<script
  type="module"
  src="./js/main.js"
></script>
```

Удалите подключения других JavaScript-файлов, если они были добавлены раньше.

### Задача 2. Запустить локальный сервер

Откройте проект через Live Server.

Проверьте, что адрес начинается с:

```text
http://
```

а не:

```text
file:///
```

### Задача 3. Вынести API

Создайте:

```text
js/api/recipesApi.js
```

Перенесите туда `getRecipes()`.

Экспортируйте функцию через named export.

Модуль не должен использовать `document` и DOM-элементы.

### Задача 4. Вынести карточку

Создайте:

```text
js/components/createRecipeCard.js
```

Перенесите туда `createRecipeCard()`.

Экспортируйте функцию.

Существующие HTML-структура и CSS-классы карточки должны сохраниться.

### Задача 5. Вынести рендер

Создайте:

```text
js/ui/renderRecipes.js
```

Импортируйте `createRecipeCard()`.

Экспортируйте:

```javascript
renderRecipes()
clearRecipes()
```

Передавайте контейнер аргументом.

### Задача 6. Вынести статус

Создайте:

```text
js/ui/status.js
```

Экспортируйте:

```javascript
setStatus()
```

Функция должна получать элемент и сообщение.

### Задача 7. Собрать `main.js`

Импортируйте API и UI-функции.

Оставьте в `main.js`:

- поиск DOM-элементов;
- `handleSearchSubmit()`;
- `addEventListener()`.

### Задача 8. Проверить пути

Проверьте:

```text
main.js -> ./api/recipesApi.js
main.js -> ./ui/renderRecipes.js
main.js -> ./ui/status.js
renderRecipes.js -> ../components/createRecipeCard.js
```

Все import должны содержать `.js`.

### Задача 9. Проверить приложение

Проверьте:

- поиск `pizza`;
- поиск `chicken`;
- пустой результат;
- loading;
- ошибочный URL;
- повторный поиск после ошибки.

### Задача 10. Исследовать Network

Откройте Network и перезагрузите страницу.

Найдите запросы:

```text
main.js
recipesApi.js
renderRecipes.js
createRecipeCard.js
status.js
```

Объясните, почему браузер загрузил эти файлы, хотя в HTML подключён только `main.js`.

## Домашняя работа

Создайте небольшое приложение **Profile Constructor**.

На странице должны находиться:

- форма с данными пользователя;
- карточка профиля;
- область для сообщений об ошибках.

Пользователь заполняет форму и нажимает кнопку `Обновить профиль`. После этого данные из формы появляются в карточке.

В этой работе не нужен API. Главная задача - самостоятельно собрать приложение из нескольких модулей и определить ответственность каждого файла.

### Итоговая структура

```text
project/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── main.js
    ├── data/
    │   └── defaultProfile.js
    ├── form/
    │   └── getProfileData.js
    ├── validation/
    │   └── validateProfile.js
    └── ui/
        ├── renderProfile.js
        └── renderErrors.js
```

Это рекомендуемая структура. Названия файлов можно изменить, но каждый модуль должен решать одну понятную задачу.

### Какие данные вводит пользователь

Добавьте в форму следующие поля:

- имя;
- профессия или роль;
- краткое описание;
- ссылка на изображение;
- цвет оформления карточки.

Для выбора цвета можно использовать:

```html
<input
  type="color"
  name="accentColor"
  value="#6c5ce7"
>
```

Объект с данными профиля может выглядеть так:

```javascript
const profile = {
  name: "Alex Morgan",
  role: "Frontend Student",
  description: "Изучаю JavaScript и создаю первые интерфейсы.",
  avatar: "https://example.com/avatar.jpg",
  accentColor: "#6c5ce7",
};
```

Ссылка на изображение может быть необязательной. Если поле осталось пустым, показывайте заранее выбранное изображение или простой блок с инициалами пользователя.

### Задача 1. Создать форму и карточку

Сначала подготовьте HTML-разметку.

В форме должны находиться поля с атрибутами `name`:

```text
name
role
description
avatar
accentColor
```

Добавьте кнопку с `type="submit"`.

Рядом с формой создайте карточку профиля. В карточке подготовьте элементы для:

- изображения;
- имени;
- роли;
- описания.

Также добавьте отдельный контейнер, в котором будут появляться сообщения об ошибках.

### Задача 2. Подключить `main.js` как модуль

```html
<script
  type="module"
  src="./js/main.js"
></script>
```

Запустите проект через Live Server. Не открывайте `index.html` напрямую через `file:///`.

### Задача 3. Создать начальный профиль

В файле:

```text
js/data/defaultProfile.js
```

создайте объект с начальными данными и экспортируйте его с помощью named export:

```javascript
export const defaultProfile = {
  name: "Peter Parker",
  role: "Spider Man",
  description: "Спасаю людей от преступников.",
  avatar: "",
  accentColor: "#6c5ce7",
};
```

После загрузки страницы эти данные должны отображаться в карточке.

### Задача 4. Получить данные из формы

В файле:

```text
js/form/getProfileData.js
```

создайте и экспортируйте функцию:

```javascript
getProfileData(form)
```

Функция должна получить значения полей формы и вернуть обычный объект:

```javascript
return {
  name: "Mia Stone",
  role: "Web Designer",
  description: "Создаю понятные и удобные интерфейсы.",
  avatar: "https://example.com/mia.jpg",
  accentColor: "#0984e3",
};
```

Этот модуль только читает данные формы. Он не должен изменять карточку или выводить ошибки.

### Задача 5. Проверить данные

В файле:

```text
js/validation/validateProfile.js
```

создайте и экспортируйте функцию:

```javascript
validateProfile(profile)
```

Минимальные правила:

- имя не должно быть пустым;
- роль не должна быть пустой;
- описание не должно быть длиннее 150 символов.

Функция должна возвращать массив найденных ошибок.

Например:

```javascript
[
  "Введите имя",
  "Описание не должно быть длиннее 150 символов",
]
```

Если данные заполнены правильно, функция возвращает пустой массив:

```javascript
[]
```

Модуль валидации не должен работать с DOM.

### Задача 6. Отобразить профиль

В файле:

```text
js/ui/renderProfile.js
```

создайте и экспортируйте функцию:

```javascript
renderProfile(profile)
```

Функция должна:

- изменить имя в карточке;
- изменить роль;
- изменить описание;
- изменить изображение, если ссылка указана;
- применить выбранный цвет оформления.

Для имени, роли и описания используйте `textContent`, потому что эти значения вводит пользователь.

Не вставляйте пользовательский текст через `innerHTML`.

### Задача 7. Отобразить ошибки

В файле:

```text
js/ui/renderErrors.js
```

создайте и экспортируйте две функции:

```javascript
renderErrors(errors)
clearErrors()
```

Если массив содержит ошибки, покажите их около формы. Если ошибок нет, старые сообщения должны исчезнуть.

### Задача 8. Собрать приложение в `main.js`

В `main.js`:

1. Импортируйте `defaultProfile`.
2. Импортируйте функции остальных модулей.
3. Покажите начальный профиль после загрузки страницы.
4. Добавьте обработчик события `submit` для формы.
5. Отмените стандартную отправку формы с помощью `event.preventDefault()`.
6. Получите объект профиля из формы.
7. Проверьте его с помощью `validateProfile()`.
8. Если есть ошибки, покажите их и не обновляйте карточку.
9. Если ошибок нет, очистите сообщения и обновите профиль.

Общий поток приложения:

```text
Пользователь заполняет форму
            ↓
getProfileData() создаёт объект
            ↓
validateProfile() проверяет объект
            ↓
есть ошибки? -> renderErrors()
            ↓ нет
clearErrors() -> renderProfile()
```

### Обязательные требования

1. `main.js` подключён с `type="module"`.
2. В проекте используется не менее четырёх собственных модулей.
3. Для импорта используются относительные пути и расширение `.js`.
4. Данные формы собираются в один объект.
5. Валидация не работает с DOM.
6. Пользовательский текст выводится через `textContent`.
7. При ошибке карточка не обновляется.
8. После исправления формы старые ошибки исчезают.
9. Приложение не содержит ошибок в консоли.
10. Внешний вид карточки создан самостоятельно.

### Дополнительные задания

Эти возможности не обязательны:

- обновлять карточку сразу во время ввода;
- добавить кнопку сброса к начальному профилю;
- показывать инициалы, если ссылка на изображение не указана;
- сохранить профиль в `localStorage`;
- добавить переключение светлой и тёмной темы;
- добавить счётчик оставшихся символов для описания.

Главная цель домашней работы - не количество функций и не сложность дизайна. Важно, чтобы данные, валидация и отображение были разделены между модулями, а `main.js` связывал их в одно приложение.

## Полезные ссылки

- [Модули JavaScript на Доке](https://doka.guide/js/modules/)
- [JavaScript modules на MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [import на MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
- [export на MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
