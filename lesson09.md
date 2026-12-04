# Лекция 9. Браузерные API: URL, таймеры и хранение состояния

![](./images/BOM.png)

## Цели лекции

После лекции вы сможете:

- объяснить разницу между `document` и окружением браузера;
- читать текущий адрес через `location` и `URL`;
- работать с query-параметрами через `URLSearchParams`;
- объяснять, что такое состояние интерфейса;
- обновлять URL без перезагрузки через History API;
- обрабатывать навигацию по истории через событие `popstate`;
- запускать и отменять `setTimeout()` и `setInterval()`;
- видеть разницу между синхронным и асинхронным выполнением;
- выбирать между памятью, URL, `sessionStorage` и `localStorage`;
- сохранять простые строковые настройки;
- сохранять выбранный язык и тему интерфейса;
- синхронизировать простое состояние между вкладками;
- понимать ограничения и риски Web Storage.

## От страницы к браузерным API

В лекциях 7 и 8 мы работали с документом:

- находили элементы;
- создавали карточки;
- изменяли текст и классы;
- обрабатывали события;
- читали формы.

Все это связано с DOM и объектом `document`. Но веб-приложению также нужны возможности браузера:

- прочитать адрес страницы;
- сохранить настройки;
- восстановить черновик;
- запустить таймер;
- узнать системную цветовую схему;
- реагировать на изменение данных в другой вкладке.

Для этого браузер предоставляет набор API через глобальные объекты.

## Что такое состояние интерфейса

Состояние интерфейса - это данные, от которых зависит то, что пользователь видит на странице и что может с ней сделать.

Примеры состояния:

- текст в поле поиска;
- выбранный фильтр;
- текущая страница каталога;
- открытая вкладка;
- цветовая тема;
- содержимое незавершенной формы;
- сообщение о сохранении;
- оставшееся время таймера.

Один и тот же HTML может выглядеть и вести себя по-разному в зависимости от текущего состояния.

```text
состояние -> логика JavaScript -> отображение в DOM
```

Например, пользователь нажал кнопку `Dark theme`. JavaScript сохранил выбранное значение в переменную и применил его к странице:

```javascript
const theme = "dark";

document.documentElement.dataset.theme = theme;
```

Значение `"dark"` - это состояние. Атрибут `data-theme="dark"` и изменившиеся цвета страницы - его отображение в DOM.

Важно различать состояние и его отображение. Текст внутри элемента, активный класс и видимая карточка - это представление состояния в DOM. Само значение может находиться в переменной, URL или браузерном хранилище.

В этой лекции мы разберем несколько видов состояния:

- временное, которое достаточно хранить во время работы страницы;
- адресное, которое должно восстанавливаться из ссылки;
- сохраняемое, которое должно переживать перезагрузку;
- состояние одной вкладки и состояние, общее для нескольких вкладок.

Сначала изучим доступные браузерные API, а затем сформулируем правила выбора между ними.

## Что такое BOM

**BOM** расшифровывается как **Browser** **Object Model**. Это удобный учебный термин для объектов браузерного окружения:

- `window`;
- `location`;
- `history`;
- `localStorage`;
- `sessionStorage`;
- таймеры.

В отличие от DOM, BOM не является одной отдельной стандартизированной моделью. В современной документации чаще говорят о конкретных Web API.

Практическое разделение:

```text
document и элементы страницы -> DOM

location, history, storage, timers -> Browser APIs
```

### `window` и `globalThis`

В обычной вкладке браузера `window` представляет глобальное окно.

```javascript
console.log(window.document === document);
console.log(window.location === location);
console.log(window.localStorage === localStorage);
```

Многие свойства `window` доступны без префикса:

```javascript
window.setTimeout(() => {
  console.log("Done");
}, 1000);

setTimeout(() => {
  console.log("Done");
}, 1000);
```

Оба варианта работают в браузере.

`globalThis` предоставляет стандартный способ обратиться к глобальному объекту в разных средах:

```javascript
console.log(globalThis === window);
```

В этой лекции будем использовать привычные короткие имена: `location`, `history`, `localStorage` и `setTimeout`.

## Адрес страницы

URL - это не просто строка. Он состоит из частей, каждая из которых имеет свое назначение.

```text
https://example.com:443/courses?page=2&level=basic#results
^^^^^^^ ^^^^^^^^^^^ ^^^ ^^^^^^^ ^^^^^^^^^^^^^^^^^^^ ^^^^^^^^
protocol hostname   port pathname        search          hash
```

| Часть | Пример            | Назначение                            |
| ---------- | ----------------------- | ----------------------------------------------- |
| protocol   | `https:`              | Протокол доступа                 |
| hostname   | `example.com`         | Имя сервера                           |
| port       | `443`                 | Порт, часто не указан явно |
| pathname   | `/courses`            | Путь к ресурсу                      |
| search     | `?page=2&level=basic` | Query-параметры                        |
| hash       | `#results`            | Фрагмент внутри страницы  |

Комбинация протокола, имени хоста и порта называется origin:

```text
https://example.com:443
```

Origin важен для безопасности браузера. Например, доступ к Web Storage и допустимые адреса для History API зависят от origin.

### Объект `location`

Объект `location` содержит адрес текущего документа и позволяет выполнить навигацию. Пусть страница открыта по адресу:

```text
https://example.com/courses?search=javascript&level=basic#results
```

Полезные свойства:

```javascript
console.log(location.href);
console.log(location.origin);
console.log(location.pathname);
console.log(location.search);
console.log(location.hash);
```

Результат:

```text
href:     https://example.com/courses?search=javascript&level=basic#results
origin:   https://example.com
pathname: /courses
search:   ?search=javascript&level=basic
hash:     #results
```

### Объект `URL`

Объект `URL` удобнее, чем ручная работа со строками.

```javascript
const currentUrl = new URL(location.href);

console.log(currentUrl.pathname);
console.log(currentUrl.searchParams.get("search"));
console.log(currentUrl.hash);
```

Можно создать URL относительно текущей страницы:

```javascript
const coursesUrl = new URL("./courses.html", location.href);

console.log(coursesUrl.href);
```

Не склеивайте адреса вручную, если можно использовать `URL`.

`location` и `URL` похожи набором свойств, но решают разные задачи:

| Инструмент | Для чего использовать                                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `location`         | Прочитать адрес текущей страницы, перейти по другому адресу или перезагрузить страницу |
| `URL`              | Безопасно разобрать, собрать или изменить любой адрес как объект                                           |
| `URLSearchParams`  | Прочитать и изменить параметры после знака `?`                                                                             |

Изменение обычного объекта `URL` само по себе не меняет адрес страницы:

```javascript
const url = new URL(location.href);
url.searchParams.set("page", "2");

console.log(url.href);
console.log(location.href);
```

Чтобы применить новый адрес, нужно отдельно использовать `location`, ссылку или History API.

### Переход на другой адрес

`location.assign()` открывает новый адрес и сохраняет текущую страницу в истории:

```javascript
location.assign("./courses.html");
```

`location.replace()` заменяет текущую запись истории:

```javascript
location.replace("./login.html");
```

После `replace()` пользователь не сможет вернуться к замененной записи кнопкой Back.

`location.reload()` перезагружает текущую страницу:

```javascript
location.reload();
```

Не вызывайте эти методы в учебной консоли на несохраненной странице без необходимости.

## Query-параметры

Query-параметры находятся после знака `?`:

```text
?search=javascript&level=basic&page=2
```

Они хорошо подходят для состояния, которое пользователь может захотеть:

- сохранить в закладках;
- отправить другому человеку;
- восстановить после перезагрузки;
- изменить кнопками Back и Forward.

Например:

- поиск;
- фильтры;
- сортировка;
- номер страницы;
- выбранная вкладка каталога.

Не помещайте в URL пароли, токены и чувствительные данные. URL может попасть в историю браузера, журналы сервера, аналитику и заголовок `Referer`.

## `URLSearchParams`

Создадим объект из текущей строки запроса:

```javascript
const params = new URLSearchParams(location.search);
```

### Чтение параметров

```javascript
const search = params.get("search") ?? "";
const level = params.get("level") ?? "all";
const page = Number(params.get("page") ?? 1);

console.log({ search, level, page });
```

`get()` возвращает строку или `null`. Если ожидается число или boolean, значение нужно преобразовать.

### Проверка параметра

```javascript
const onlyAvailable = params.has("available");
```

Адрес:

```text
?available
```

дает `true`.

### Несколько значений

Для повторяющегося параметра используйте `getAll()`:

```text
?tag=dom&tag=events&tag=storage
```

```javascript
const tags = params.getAll("tag");

console.log(tags);
```

Результат:

```javascript
["dom", "events", "storage"]
```

### Изменение параметров

`set()` задает одно значение:

```javascript
params.set("search", "arrays");
params.set("page", "1");
```

`append()` добавляет еще одно значение:

```javascript
params.append("tag", "dom");
params.append("tag", "events");
```

`delete()` удаляет параметр:

```javascript
params.delete("level");
```

`toString()` создает query-строку без начального знака `?`:

```javascript
console.log(params.toString());
```

## Обновление URL без перезагрузки

Обычный переход по ссылке загружает новый документ. Но иногда нужно изменить адрес, сохранив текущую страницу: например, записать в URL фильтры уже отрисованного каталога.

Для этого используется History API. Он работает с историей текущей вкладки - последовательностью адресов, между которыми пользователь перемещается кнопками Back и Forward.

```text
/catalog?page=1 -> /catalog?page=2 -> /course/17
```

History API меняет запись в этой последовательности, но не загружает новый HTML автоматически. Поэтому после изменения адреса приложение само должно обновить интерфейс.

Форма фильтров:

```html
<form id="filters-form">
  <label for="course-search">Search</label>
  <input id="course-search" name="search" type="search">

  <label for="course-level">Level</label>
  <select id="course-level" name="level">
    <option value="all">All</option>
    <option value="basic">Basic</option>
    <option value="advanced">Advanced</option>
  </select>

  <button type="submit">Apply</button>
</form>
```

Обновим URL при отправке:

```javascript
const filtersForm = document.querySelector("#filters-form");

function createFiltersUrl(values) {
  const url = new URL(location.href);

  if (values.search) {
    url.searchParams.set("search", values.search);
  } else {
    url.searchParams.delete("search");
  }

  if (values.level !== "all") {
    url.searchParams.set("level", values.level);
  } else {
    url.searchParams.delete("level");
  }

  return url;
}

function handleFiltersSubmit(event) {
  event.preventDefault();

  const values = {
    search: filtersForm.elements.search.value.trim(),
    level: filtersForm.elements.level.value,
  };

  const url = createFiltersUrl(values);

  history.replaceState(null, "", url);
}

filtersForm.addEventListener("submit", handleFiltersSubmit);
```

`history.replaceState()` меняет текущую запись истории без перезагрузки.

Это хороший выбор, когда мы лишь синхронизируем текущие фильтры с адресом.

### `pushState()` и `replaceState()`

- `pushState()` добавляет новую запись в историю;
- `replaceState()` заменяет текущую запись;
- оба метода требуют URL того же origin;
- прямой вызов этих методов не создает событие `popstate`.

Сигнатуры методов:

```javascript
history.pushState(state, "", url);
history.replaceState(state, "", url);
```

- `state` - небольшие данные, связанные с записью истории, или `null`;
- второй аргумент исторически назывался `title`, но обычно передается пустая строка;
- `url` - новый адрес в пределах того же origin.

Новый URL не обязан существовать как отдельный HTML-файл в момент вызова. Но если пользователь обновит страницу по этому адресу, сервер должен уметь вернуть приложение. Это станет важным при деплое проекта с клиентским роутером.

Если каждое изменение строки поиска добавлять через `pushState()`, кнопка Back может потребовать много нажатий. Для частых изменений фильтров обычно удобнее `replaceState()`.

Для переходов между логическими экранами может подойти `pushState()`, но полноценный клиентский роутинг будет рассмотрен позже вместе с SPA.

### Кнопки Back, Forward и событие `popstate`

Когда пользователь переходит между записями истории кнопками браузера, объект `window` получает событие `popstate`.

```javascript
window.addEventListener("popstate", function (event) {
  console.log("Current URL:", location.href);
  console.log("History state:", event.state);
});
```

Событие сообщает, что адрес уже изменился. Обработчик должен прочитать новое состояние и обновить интерфейс.

```text
пользователь нажал Back
-> браузер изменил текущую запись истории
-> возникло событие popstate
-> приложение прочитало URL
-> приложение перерисовало интерфейс
```

Сам вызов `pushState()` или `replaceState()` событие `popstate` не запускает. Код, который изменил URL, должен обновить интерфейс самостоятельно.

### Восстановление формы из URL

```javascript
function getFiltersFromUrl() {
  const params = new URLSearchParams(location.search);

  return {
    search: params.get("search") ?? "",
    level: params.get("level") ?? "all",
  };
}

function fillFiltersForm(form, values) {
  form.elements.search.value = values.search;
  form.elements.level.value = values.level;
}

const initialFilters = getFiltersFromUrl();
fillFiltersForm(filtersForm, initialFilters);
```

Порядок запуска приложения:

```text
прочитать URL
-> заполнить форму
-> отфильтровать данные
-> отрисовать интерфейс
```

В этом примере фильтры всегда восстанавливаются из URL. После загрузки страницы, Back или Forward приложение снова читает адрес и обновляет форму и список курсов. Так значения в интерфейсе не расходятся со значениями в ссылке.

## Hash

`location.hash` содержит часть адреса после `#`:

```text
https://example.com/course.html#homework
```

```javascript
console.log(location.hash);
```

Для обычной навигации по разделам JavaScript часто не нужен:

```html
<nav aria-label="On this page">
  <a href="#theory">Theory</a>
  <a href="#practice">Practice</a>
  <a href="#homework">Homework</a>
</nav>

<section id="theory">...</section>
<section id="practice">...</section>
<section id="homework">...</section>
```

Браузер сам прокрутит страницу к элементу с соответствующим `id`.

Если нужно реагировать на изменение hash:

```javascript
window.addEventListener("hashchange", function () {
  console.log(location.hash);
});
```

Не используйте hash как замену полноценному роутеру без понятной причины.

## Таймеры

Таймеры позволяют запланировать выполнение функции.

- `setTimeout()` запускает функцию один раз;
- `setInterval()` запускает функцию периодически;
- `clearTimeout()` отменяет timeout;
- `clearInterval()` отменяет interval.

Задержка указывается в миллисекундах.

### Синхронный и асинхронный код

Синхронный код выполняется последовательно, строка за строкой:

```javascript
console.log("First");
console.log("Second");
```

Асинхронная операция позволяет запланировать действие на будущее и продолжить выполнение программы. Таймер - первый простой пример такой операции:

```javascript
console.log("First");

setTimeout(function () {
  console.log("Later");
}, 1000);

console.log("Second");
```

Результат:

```text
First
Second
Later
```

JavaScript передает таймер браузеру и продолжает выполнять следующий код. Когда время истечет, callback будет поставлен на выполнение.

Позже в курсе мы подробнее разберем асинхронность, запросы и способы ожидания результата. Сейчас достаточно понимать две идеи:

- таймер не останавливает выполнение всего файла;
- callback выполнится не раньше указанной задержки, но может выполниться позже.

Механизм, который координирует такое выполнение, называется Event Loop. Подробно изучать его в этой лекции не нужно.

## `setTimeout()`

```javascript
const timeoutId = setTimeout(function () {
  console.log("Saved");
}, 2000);
```

Функция выполнится не раньше указанной задержки. Браузер может вызвать ее позже, если основной поток занят или вкладка находится в фоне.

Даже задержка `0` не означает немедленный запуск:

```javascript
console.log("A");

setTimeout(function () {
  console.log("B");
}, 0);

console.log("C");
```

Результат:

```text
A
C
B
```

Текущий синхронный код завершается раньше callback таймера.

### Отмена timeout

```javascript
const timeoutId = setTimeout(function () {
  console.log("This message will not appear");
}, 3000);

clearTimeout(timeoutId);
```

### Сообщение, которое исчезает

```html
<p id="save-status" aria-live="polite"></p>
```

```javascript
const saveStatus = document.querySelector("#save-status");

let hideStatusTimeoutId = null;

function showTemporaryStatus(message) {
  saveStatus.textContent = message;

  if (hideStatusTimeoutId !== null) {
    clearTimeout(hideStatusTimeoutId);
  }

  hideStatusTimeoutId = setTimeout(function () {
    saveStatus.textContent = "";
    hideStatusTimeoutId = null;
  }, 2000);
}
```

При повторном вызове старый таймер отменяется. Сообщение не исчезнет слишком рано.

## `setInterval()`

```javascript
const intervalId = setInterval(function () {
  console.log("Tick");
}, 1000);
```

Остановить интервал:

```javascript
clearInterval(intervalId);
```

### Не запускайте несколько интервалов

```javascript
let intervalId = null;

function startCounter() {
  if (intervalId !== null) return;

  intervalId = setInterval(function () {
    console.log("Tick");
  }, 1000);
}

function stopCounter() {
  if (intervalId === null) return;

  clearInterval(intervalId);
  intervalId = null;
}
```

### Таймер обратного отсчета

Для отображения прошедшего времени лучше опираться на реальное время, а не только уменьшать число при каждом вызове.

```javascript
const duration = 10_000;
const finishTime = Date.now() + duration;

const intervalId = setInterval(function () {
  const remaining = Math.max(0, finishTime - Date.now());
  const seconds = Math.ceil(remaining / 1000);

  console.log(seconds);

  if (remaining === 0) {
    clearInterval(intervalId);
    console.log("Finished");
  }
}, 250);
```

Таймер проверяется чаще, но значение вычисляется через `Date.now()`. Это уменьшает накопление ошибки при задержках вкладки.

Для плавной JavaScript-анимации обычно используют `requestAnimationFrame()`, а не `setInterval()`.

## Web Storage

![](./images/localstorage.png)

Web Storage предоставляет два хранилища:

- `localStorage`;
- `sessionStorage`.

Оба хранят пары `ключ -> строка`.

### Жизненный цикл состояния

До изучения методов полезно сравнить все уже знакомые места для состояния.

| Место           | После перезагрузки | После закрытия вкладки | Доступно другой вкладке | Можно передать ссылкой |
| -------------------- | ----------------------------------- | ------------------------------------------ | -------------------------------------------- | ------------------------------------------ |
| Переменная | Нет                              | Нет                                     | Нет                                       | Нет                                     |
| URL                  | Да                                | Да                                       | Да                                         | Да                                       |
| `sessionStorage`   | Да                                | Нет                                     | Нет                                       | Нет                                     |
| `localStorage`     | Да                                | Обычно да                          | Да, для того же origin            | Нет                                     |

Эта таблица описывает жизненный цикл данных, но не заменяет проектное решение. Например, URL хорошо подходит для фильтров, но не подходит для чувствительных данных. `localStorage` переживает закрытие вкладки, но пользователь может очистить его в любой момент.

### Сравнение

| Возможность                                 | `localStorage`  | `sessionStorage`                                        |
| ------------------------------------------------------ | ----------------- | --------------------------------------------------------- |
| Переживает перезагрузку          | Да              | Да                                                      |
| Переживает закрытие вкладки   | Обычно да | Нет                                                    |
| Доступно вкладкам того же origin | Да              | Нет, область связана с вкладкой |
| Подходит для                                | Настроек  | Временного черновика                   |

Поведение хранения может зависеть от настроек приватности, режима браузера и политики пользователя. Приложение не должно считать Web Storage безусловно доступным.

### Origin

Хранилище разделяется по origin:

```text
protocol + hostname + port
```

Эти адреса относятся к разным origin:

```text
http://example.com
https://example.com
https://example.com:8080
```

Они не используют одно общее `localStorage`.

### Web Storage синхронный

Операции `getItem()`, `setItem()` и `removeItem()` синхронны. Пока операция выполняется, JavaScript продолжить работу не может.

Поэтому Web Storage подходит для небольших настроек, но не для:

- больших наборов данных;
- файлов;
- большого офлайн-кэша;
- частых записей на каждом движении мыши;
- полноценной базы данных.

Для более сложного клиентского хранения существует IndexedDB, но она не входит в эту лекцию.

## Методы `Storage`

`localStorage` и `sessionStorage` используют одинаковые методы.

### `setItem()`

```javascript
localStorage.setItem("course:theme", "dark");
```

### `getItem()`

```javascript
const theme = localStorage.getItem("course:theme");

console.log(theme);
```

Если ключа нет, результатом будет `null`.

### `removeItem()`

```javascript
localStorage.removeItem("course:theme");
```

### `clear()`

```javascript
localStorage.clear();
```

`clear()` удаляет все ключи текущего origin, включая данные других частей приложения.

В рабочем проекте безопаснее удалять только собственные ключи через `removeItem()`.

### `length` и `key()`

```javascript
for (let index = 0; index < localStorage.length; index += 1) {
  const key = localStorage.key(index);

  if (key !== null) {
    console.log(key, localStorage.getItem(key));
  }
}
```

Порядок ключей не стоит использовать как часть логики приложения.

## Имена ключей

Используйте понятный префикс проекта:

```javascript
const STORAGE_KEYS = {
  theme: "js-course:theme",
  language: "js-course:language",
  draft: "js-course:feedback-draft",
};
```

Так меньше риск столкновения ключей. Не размазывайте строки с ключами по всему файлу.

## Строки, числа и boolean

Storage хранит строки:

```javascript
localStorage.setItem("js-course:page-size", "12");

const pageSize = Number(
  localStorage.getItem("js-course:page-size") ?? 12
);
```

Boolean можно записать явно:

```javascript
localStorage.setItem("js-course:compact", String(true));

const isCompact =
  localStorage.getItem("js-course:compact") === "true";
```

Для простых настроек достаточно хранить отдельные строковые значения. Сохранение массивов и объектов рассмотрим позже.

## Переключение языка кнопками

Сохраним выбранный язык как строку `"ru"` или `"en"`.

HTML:

```html
<button type="button" data-language="ru">Русский</button>
<button type="button" data-language="en">English</button>

<p id="greeting"></p>
```

JavaScript:

```javascript
const LANGUAGE_KEY = "js-course:language";
const languageButtons = document.querySelectorAll("[data-language]");
const greeting = document.querySelector("#greeting");

function applyLanguage(language) {
  document.documentElement.lang = language;
  greeting.textContent = language === "ru" ? "Добро пожаловать" : "Welcome";
}

const savedLanguage = localStorage.getItem(LANGUAGE_KEY);
const initialLanguage = savedLanguage === "ru" ? "ru" : "en";

applyLanguage(initialLanguage);

languageButtons.forEach(function (button) {
  button.addEventListener("click", function () {
    const language = button.dataset.language;

    localStorage.setItem(LANGUAGE_KEY, language);
    applyLanguage(language);
  });
});
```

Последовательность действий:

```text
пользователь нажал кнопку
-> язык записан в localStorage
-> интерфейс обновлен
-> после перезагрузки значение прочитано снова
```

Важно выполнить оба действия: сохранить новое значение и сразу обновить текущий интерфейс. `localStorage.setItem()` сам по себе не изменяет текст на странице.

## Что нельзя хранить

Не сохраняйте в Web Storage:

- пароли;
- секретные ключи;
- платежные данные;
- чувствительные персональные данные;
- секреты аутентификации без специально спроектированной модели безопасности.

Любой JavaScript, который выполняется на странице, может обратиться к Web Storage. При XSS-уязвимости данные могут быть прочитаны злоумышленником.

### Почему данным из Storage нельзя доверять

Пользователь может открыть DevTools и изменить, удалить или создать любое значение в Web Storage. Значение также может остаться от старой версии приложения или быть повреждено расширением браузера.

Поэтому данные из Storage нужно считать внешними входными данными:

- проверять допустимые значения;
- использовать значение по умолчанию, если сохраненное значение неизвестно;
- не принимать на их основе серверные решения о правах доступа, оплате или владельце данных.

Например, эта запись не делает пользователя администратором:

```javascript
localStorage.setItem("role", "admin");
```

Настоящие права должен проверять сервер при каждом защищенном запросе.

### XSS и Web Storage

XSS возникает, когда злоумышленнику удается выполнить свой JavaScript в контексте страницы. Такой код получает те же возможности, что и код приложения, включая доступ к `localStorage` и `sessionStorage` этого origin.

```text
небезопасный ввод
-> выполнение чужого JavaScript на странице
-> чтение доступных данных
-> отправка данных злоумышленнику
```

Поэтому нельзя считать Web Storage защищенным сейфом. Предотвращение XSS, безопасный вывод данных, серверная валидация и правильная архитектура аутентификации работают вместе.

Архитектуру аутентификации нельзя выбирать только по принципу удобства. Она должна проектироваться с учетом серверной части, модели угроз и политики безопасности.

## Сохранение черновика в `sessionStorage`

Разметка:

```html
<label for="feedback">Feedback</label>
<textarea id="feedback" name="feedback"></textarea>
<button id="clear-draft" type="button">Clear draft</button>
<p id="draft-status" aria-live="polite"></p>
```

JavaScript:

```javascript
const feedback = document.querySelector("#feedback");
const clearDraftButton = document.querySelector("#clear-draft");
const draftStatus = document.querySelector("#draft-status");

const DRAFT_KEY = "js-course:feedback-draft";

feedback.value = sessionStorage.getItem(DRAFT_KEY) ?? "";

feedback.addEventListener("input", function () {
  sessionStorage.setItem(DRAFT_KEY, feedback.value);
  draftStatus.textContent = "Draft saved";
});

clearDraftButton.addEventListener("click", function () {
  sessionStorage.removeItem(DRAFT_KEY);
  feedback.value = "";
  draftStatus.textContent = "Draft removed";
});
```

Для учебного короткого текста запись на `input` допустима. В большом приложении слишком частые записи стараются ограничивать.

## Переключение темы кнопками

Тему также можно хранить одним строковым значением.

HTML:

```html
<button type="button" data-theme="light">Light theme</button>
<button type="button" data-theme="dark">Dark theme</button>
```

CSS:

```css
:root {
  color-scheme: light;
  --page-bg: #ffffff;
  --page-color: #1d1d1f;
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --page-bg: #151515;
  --page-color: #f5f5f5;
}

body {
  background: var(--page-bg);
  color: var(--page-color);
}
```

JavaScript:

```javascript
const THEME_KEY = "js-course:theme";
const themeButtons = document.querySelectorAll("[data-theme]");

function applyTheme(theme) {
  document.documentElement.dataset.theme = theme;
}

const savedTheme = localStorage.getItem(THEME_KEY);
const initialTheme = savedTheme === "dark" ? "dark" : "light";

applyTheme(initialTheme);

themeButtons.forEach(function (button) {
  button.addEventListener("click", function () {
    const theme = button.dataset.theme;

    localStorage.setItem(THEME_KEY, theme);
    applyTheme(theme);
  });
});
```

После перезагрузки приложение сначала читает сохраненное значение, а затем применяет тему. Если значения нет или оно неизвестно, используется светлая тема.

## Событие `storage`

Если `localStorage` изменился в одном документе, другие документы того же origin могут получить событие `storage`.

```javascript
window.addEventListener("storage", function (event) {
  if (event.key !== THEME_KEY) return;

  const theme = event.newValue === "dark" ? "dark" : "light";

  applyTheme(theme);
});
```

Полезные свойства события:

- `event.key`;
- `event.oldValue`;
- `event.newValue`;
- `event.url`;
- `event.storageArea`.

Важное правило:

> `storage` не срабатывает в той же вкладке, которая вызвала `setItem()`.

Текущую вкладку обновляйте сразу после записи. Событие используйте для других вкладок.

Для `sessionStorage` область обмена ограничена текущей вкладкой и связанными с ней документами, поэтому для обычной синхронизации отдельных вкладок используют `localStorage`.

## Что и где сохранять

Теперь можно выбрать подходящее место для разных данных:

- поиск, фильтры и сортировку - в URL, если состоянием нужно поделиться;
- тему и настройки интерфейса - в `localStorage`, если они нужны при следующем посещении;
- черновик текущей вкладки - в `sessionStorage`, если он должен пережить перезагрузку;
- временное состояние интерфейса - в обычной переменной, если сохранять его не нужно;
- пароли, токены и другие секретные данные - не хранить во frontend-хранилищах.

Перед сохранением задайте вопрос: нужно ли восстановить это значение после перезагрузки, использовать в другой вкладке или передать через ссылку?

## Сброс состояния приложения

Не вызывайте `localStorage.clear()`.

Удалите только ключи приложения:

```javascript
function resetAppStorage() {
  localStorage.removeItem(STORAGE_KEYS.theme);
  localStorage.removeItem(STORAGE_KEYS.language);
  sessionStorage.removeItem(STORAGE_KEYS.draft);
}
```

После удаления данных обновите интерфейс явно:

```javascript
function resetApp() {
  resetAppStorage();

  applyTheme("light");
  applyLanguage("en");

  feedback.value = "";
  draftStatus.textContent = "Settings reset";
}
```

Удаление данных само по себе не перерисовывает страницу.

## Частые ошибки

### Все состояние сохраняется в `localStorage`

Фильтры удобнее хранить в URL, если ссылкой нужно делиться.

### Значение читается без преобразования

```javascript
const pageSize = localStorage.getItem("page-size");
```

Результат является строкой или `null`. Для числа нужен `Number()` и значение по умолчанию.

### Значение сохранено, но интерфейс не обновлен

```javascript
localStorage.setItem("theme", "dark");
```

Эта строка меняет хранилище, но не стили страницы. После записи вызовите функцию, которая применяет тему к DOM.

### Используется `localStorage.clear()`

Метод удаляет все ключи origin. Удаляйте только ключи своего приложения.

### Ожидается событие `storage` в текущей вкладке

Оно предназначено для других документов с общим хранилищем. Текущий интерфейс обновляйте напрямую.

### Запускается несколько таймеров

Храните идентификатор и отменяйте предыдущий таймер.

### Таймер считается точными часами

Callback может выполниться позже. Для обратного отсчета сравнивайте текущее время через `Date.now()`.

## Заключение

1. BOM является учебным названием набора браузерных API.
2. `location` и `URL` описывают текущий адрес.
3. `URLSearchParams` помогает читать и изменять query-параметры.
4. Состояние, которым нужно делиться, удобно хранить в URL.
5. `pushState()` и `replaceState()` меняют историю без загрузки нового документа.
6. После Back и Forward интерфейс можно восстановить в обработчике `popstate`.
7. `setTimeout()` и `setInterval()` могут выполниться позже указанного времени.
8. Идентификаторы таймеров нужны для отмены.
9. Таймер является первым примером асинхронного поведения в браузере.
10. `localStorage` и `sessionStorage` хранят строки.
11. `localStorage` подходит для небольших долговременных настроек.
12. `sessionStorage` подходит для временного состояния вкладки.
13. Web Storage работает синхронно.
14. Простые настройки удобно хранить отдельными строковыми значениями.
15. Данным из Storage нельзя доверять без проверки.
16. Web Storage не подходит для секретных данных.
17. `storage` помогает обновить другие вкладки.
18. После изменения состояния нужно явно обновить интерфейс.

### Как эта тема связана с будущим проектом

Браузерные API из этой лекции являются основой клиентского приложения:

```text
URLSearchParams
-> состояние фильтров в адресе
-> History API и popstate
-> клиентский роутер
-> несколько экранов без полной перезагрузки
-> деплой SPA
```

Роутер автоматизирует часть работы с адресом и историей, но использует те же браузерные механизмы. Понимание `URL`, `history` и `popstate` поможет не воспринимать роутер как магию и правильно подготовить проект к публикации.

### Чек-лист

Перед завершением работы проверьте:

- фильтры восстанавливаются из URL;
- пустые параметры удаляются из URL;
- числа и boolean преобразуются из строк;
- у каждого ключа есть префикс проекта;
- неизвестное сохраненное значение заменяется значением по умолчанию;
- секретные данные не сохраняются;
- предыдущий timeout отменяется;
- interval можно остановить;
- кнопка сброса удаляет только ключи приложения;
- после записи настройки интерфейс обновляется сразу.

## Практика

Практика состоит из независимых частей.

### Часть 1. URL и фильтры курсов

Данные:

```javascript
const courses = [
  { id: 1, title: "JavaScript Basics", level: "basic" },
  { id: 2, title: "DOM Practice", level: "basic" },
  { id: 3, title: "Advanced JavaScript", level: "advanced" },
  { id: 4, title: "Browser APIs", level: "advanced" },
];
```

Разметка:

```html
<form id="courses-filter">
  <label for="search">Search</label>
  <input id="search" name="search" type="search">

  <label for="level">Level</label>
  <select id="level" name="level">
    <option value="all">All</option>
    <option value="basic">Basic</option>
    <option value="advanced">Advanced</option>
  </select>

  <button type="submit">Apply filters</button>
  <button type="reset">Reset</button>
</form>

<section id="courses-list"></section>
<p id="courses-status" aria-live="polite"></p>
```

Задачи:

1. Прочитайте `search` и `level` из `location.search`.
2. Заполните форму значениями из URL.
3. Отфильтруйте массив.
4. Отрисуйте результат.
5. При `submit` обновите URL через `replaceState()`.
6. Не добавляйте пустой `search` и значение `level=all`.
7. При `reset` очистите параметры приложения и покажите все курсы.
8. Скопируйте URL, откройте его в новой вкладке и проверьте восстановление.

### Часть 2. Временное сообщение

Разметка:

```html
<button id="save-button" type="button">Save</button>
<p id="save-status" aria-live="polite"></p>
```

Задачи:

1. После клика покажите `Saved`.
2. Скройте сообщение через 2 секунды.
3. Сохраните идентификатор timeout.
4. При повторном клике отмените предыдущий timeout.
5. Убедитесь, что сообщение не исчезает раньше времени.

### Часть 3. Черновик формы

Разметка:

```html
<label for="comment">Comment</label>
<textarea id="comment" maxlength="300"></textarea>
<button id="clear-comment" type="button">Clear draft</button>
<p id="comment-status" aria-live="polite"></p>
```

Задачи:

1. Восстановите черновик из `sessionStorage`.
2. Сохраняйте текст при `input`.
3. Добавьте ключ с префиксом проекта.
4. Очистите черновик кнопкой.
5. Проверьте перезагрузку текущей вкладки.
6. Сравните поведение после открытия другой вкладки.

### Часть 4. Настройки интерфейса

Разметка:

```html
<button type="button" data-theme="light">Light theme</button>
<button type="button" data-theme="dark">Dark theme</button>

<button type="button" data-language="ru">Русский</button>
<button type="button" data-language="en">English</button>

<p id="settings-status" aria-live="polite"></p>
```

Задачи:

1. Создайте отдельные ключи для языка и темы.
2. При загрузке прочитайте сохраненные значения.
3. Если значения отсутствуют, используйте `en` и `light`.
4. По клику на кнопку темы обновляйте `data-theme`.
5. По клику на кнопку языка обновляйте атрибут `lang` и текст статуса.
6. После каждого клика сохраняйте только одно строковое значение.
7. Перезагрузите страницу и проверьте восстановление настроек.
8. Добавьте кнопку сброса, которая удаляет только два ключа настроек.

### Часть 5. Debugging

#### Задача 1

```javascript
localStorage.setItem("theme", "dark");
```

Почему после этой строки цвет страницы не изменился? Какого действия не хватает?

#### Задача 2

```javascript
const language = localStorage.getItem("language");

document.documentElement.lang = language;
```

Что произойдет, если ключа `language` еще нет? Как задать значение `en` по умолчанию?

#### Задача 3

```javascript
const page = localStorage.getItem("page") || 1;

console.log(page + 1);
```

Почему может получиться `"21"`?

#### Задача 4

```javascript
function showSaved() {
  setTimeout(function () {
    status.textContent = "";
  }, 2000);
}
```

Почему несколько быстрых сохранений могут скрыть новое сообщение старым таймером?

#### Задача 5

```javascript
resetButton.addEventListener("click", function () {
  localStorage.clear();
});
```

Почему это опасно для большого приложения?

## Домашняя работа

Создайте страницу `Course dashboard`. Выполните ровно 10 последовательных задач.

### Исходные данные

```javascript
const courses = [
  {
    id: 1,
    title: "JavaScript Basics",
    category: "javascript",
    progress: 100,
  },
  {
    id: 2,
    title: "DOM and Events",
    category: "browser",
    progress: 65,
  },
  {
    id: 3,
    title: "Browser APIs",
    category: "browser",
    progress: 20,
  },
  {
    id: 4,
    title: "CSS Layout",
    category: "css",
    progress: 80,
  },
];

const DEFAULT_THEME = "light";
```

Начальная разметка:

```html
<header class="page-header">
  <h1>Course dashboard</h1>

  <button type="button" data-theme="light">Light theme</button>
  <button type="button" data-theme="dark">Dark theme</button>
</header>

<main>
  <form id="filters-form">
    <label for="search">Search</label>
    <input id="search" name="search" type="search">

    <label for="category">Category</label>
    <select id="category" name="category">
      <option value="all">All</option>
      <option value="javascript">JavaScript</option>
      <option value="browser">Browser</option>
      <option value="css">CSS</option>
    </select>

    <label>
      <input name="completed" type="checkbox">
      Completed only
    </label>

    <button type="submit">Apply</button>
    <button type="reset">Reset filters</button>
  </form>

  <p id="results-count"></p>
  <section id="courses-list"></section>

  <section aria-labelledby="note-title">
    <h2 id="note-title">Course note</h2>
    <textarea id="course-note" maxlength="300"></textarea>
    <button id="clear-note" type="button">Clear note</button>
  </section>

  <button id="reset-app" type="button">Reset app settings</button>
  <p id="app-status" aria-live="polite"></p>
</main>
```

### Задача 1. Информация об адресе

Создайте функцию:

```javascript
getPageInfo()
```

Она должна вернуть:

```javascript
const pageInfo = {
  href: location.href,
  pathname: location.pathname,
  search: location.search,
  hash: location.hash,
};
```

Выведите объект в консоль.

### Задача 2. Чтение фильтров из URL

Создайте функцию:

```javascript
getFiltersFromUrl()
```

Для адреса:

```text
?search=dom&category=browser&completed=true
```

она должна вернуть:

```javascript
const filters = {
  search: "dom",
  category: "browser",
  completed: true,
};
```

Преобразуйте checkbox явно:

```javascript
const completed = params.get("completed") === "true";
```

Значения по умолчанию:

```javascript
const defaultFilters = {
  search: "",
  category: "all",
  completed: false,
};
```

### Задача 3. Фильтрация и рендер

Создайте функции:

```javascript
filterCourses(items, filters)
createCourseCard(course)
renderCourses(items, container)
```

Правила:

- поиск не учитывает регистр;
- категория `all` показывает все категории;
- `completed=true` показывает курсы с `progress === 100`;
- исходный массив не изменяется;
- пустой результат показывает `Courses not found`;
- `#results-count` показывает количество найденных курсов.

### Задача 4. Восстановление формы

Создайте функцию:

```javascript
fillFiltersForm(form, filters)
```

Она должна восстановить:

- значение `search`;
- выбранную `category`;
- состояние checkbox `completed`.

При загрузке выполните действия в порядке:

```text
getFiltersFromUrl()
-> fillFiltersForm()
-> filterCourses()
-> renderCourses()
```

### Задача 5. Обновление URL

При `submit` формы:

1. отмените стандартное поведение;
2. прочитайте значения полей;
3. создайте `URL` из `location.href`;
4. добавьте непустые фильтры через `searchParams.set()`;
5. удалите значения по умолчанию через `searchParams.delete()`;
6. вызовите `history.replaceState(null, "", url)`;
7. повторно отрисуйте список.

В URL не должны оставаться:

- пустой `search`;
- `category=all`;
- `completed=false`.

### Задача 6. Сброс фильтров

Обработайте событие `reset`.

После стандартного сброса формы:

- удалите из URL только `search`, `category` и `completed`;
- покажите все курсы;
- обновите счетчик;
- не перезагружайте страницу;
- не удаляйте настройки темы.

Учтите, что событие `reset` происходит до обновления значений формы. Можно отложить чтение формы через `setTimeout(..., 0)` или использовать заранее известные значения по умолчанию.

### Задача 7. Временный статус

Создайте функцию:

```javascript
showTemporaryStatus(message)
```

Она должна:

- показать сообщение в `#app-status`;
- скрыть его через 2 секунды;
- хранить идентификатор timeout;
- отменять предыдущий timeout при новом сообщении.

Используйте ее после применения фильтров и сохранения темы.

### Задача 8. Сохранение темы

Используйте ключ:

```javascript
const THEME_KEY = "course-dashboard:theme";
```

Реализуйте значения:

- `light`;
- `dark`.

Требования:

- найдите кнопки через атрибут `data-theme`;
- используйте `light`, если сохраненного значения нет;
- применяйте тему через `document.documentElement.dataset.theme`;
- сохраняйте строку `light` или `dark` в `localStorage`;
- применяйте тему сразу после клика;
- восстановите тему после перезагрузки.

### Задача 9. Черновик заметки

Используйте ключ:

```javascript
const NOTE_KEY = "course-dashboard:course-note";
```

Требования:

- храните черновик в `sessionStorage`;
- восстановите его при загрузке;
- сохраняйте на событии `input`;
- кнопка `Clear note` удаляет только этот ключ;
- после очистки обновите интерфейс и статус.

Не сохраняйте в заметке пароли и другие чувствительные данные.

### Задача 10. Сброс и синхронизация

Кнопка `Reset app settings` должна:

- удалить `THEME_KEY` из `localStorage` и `NOTE_KEY` из `sessionStorage`;
- вернуть тему `light`;
- очистить заметку;
- не очищать весь `localStorage`;
- не изменять URL-фильтры;
- показать `App settings reset`.

Добавьте обработчик `storage`. Если тема изменилась в другой вкладке:

- проверьте новое значение;
- при удалении ключа используйте значение `light`;
- примените тему;
- не вызывайте повторный `setItem()` из обработчика.

В конце JavaScript-файла добавьте комментарий:

- почему фильтры хранятся в URL;
- почему тема хранится в `localStorage`;
- почему заметка хранится в `sessionStorage`;
- почему нельзя использовать `localStorage.clear()`;
- почему таймер может выполниться позже указанной задержки;
- почему Web Storage не подходит для секретных данных.

## Полезные ссылки

- [URLSearchParams на MDN](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [History API на MDN](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API)
- [setTimeout на MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout)
- [Web Storage API на MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [Web Storage в HTML Standard](https://html.spec.whatwg.org/dev/webstorage.html)
