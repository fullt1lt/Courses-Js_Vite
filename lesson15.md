# Лекция 15. Практический SPA-проект: роутинг, переводы, API и тема оформления

![Иллюстрация к лекции о SPA](./images/Lesson14.png)

## Введение

На прошлой лекции мы с вами собрали проект на Vite. У него уже есть `Header`, `Main`, `Footer`, главная страница и функция `renderPage()`, которая вставляет её в `#route-outlet`.

В конце мы запустили приложение такой строкой:

```javascript
renderPage(HomePage());
```

Откройте проект и посмотрите, что происходит при загрузке. Содержимое для центральной части выбираем мы сами прямо в `main.js`. А теперь представьте, что вам прислали ссылку на конкретный рецепт, например `/catalog/1`. Как приложение поймёт, что надо показать этот рецепт, если в точке входа всегда вызывается `HomePage()`?

С этого вопроса начнём лекцию. Возьмём знакомые рецепты из лекции 12 и соберём приложение, в котором можно открыть каталог, перейти к рецепту, поменять язык интерфейса и вернуться назад. Этот проект станет основой вашей работы на каникулы.

## Что такое SPA

![Сравнение SPA и сайта с отдельными HTML-документами](./images/spavsmpa.jpg)

`SPA` расшифровывается как `Single Page Application`. При первом открытии браузер загружает HTML-документ, стили и JavaScript. При переходе внутри приложения этот же документ продолжает работать, а JavaScript меняет содержимое нужной части страницы.

На экране у нас может быть сколько угодно разделов. Например, на главной вы видите описание сайта, в каталоге - список рецептов, а по адресу `/catalog/1` - ингредиенты и шаги приготовления. В нашем проекте все эти разделы появляются внутри одного `<main id="route-outlet">`.

На лекции 9 мы уже видели, что браузер умеет менять адрес без загрузки нового HTML-документа. Для ссылки внутри SPA теперь нужно согласовать три вещи: адрес в строке браузера, запись в истории и содержимое экрана. Этим занимается клиентский роутер. Когда пользователь нажимает «Назад» или «Вперёд», экран должен снова соответствовать адресу.

### Что мы берём из лекции 14

Откройте свой проект и запустите его через `npm run dev`. В `src/main.js` у вас уже есть такой фрагмент:

```javascript
appElement.innerHTML = `
  ${Header()}
  ${Main()}
  ${Footer()}
`;
```

Он создаёт общую оболочку приложения. При переходе в каталог или к рецепту в ней меняется только содержимое `Main()`. Если пользователь открыл переключатель в Header или поставил фокус на ссылку в нём, сама навигация между разделами не пересоздаёт эти элементы.

В лекции мы продолжим использовать алиас `@` для `src`, общие экспорты через `index.js` и SCSS рядом с компонентами. Новые папки появятся в тот момент, когда мы напишем код, который в них лежит.

## Связываем адрес со страницей

### Добавляем первые страницы

Сначала нам нужны два экрана, между которыми можно перейти. `HomePage()` уже есть. Подготовим каталог с временной подписью. Чуть дальше на его месте появится настоящий список.

Файл `src/pages/CatalogPage/CatalogPage.js`.

```javascript
export function CatalogPage() {
  return `
    <section class="container">
      <h1>Рецепты</h1>
      <p>Здесь появится список рецептов.</p>
    </section>
  `;
}
```

Рядом создадим `src/pages/CatalogPage/index.js`. Таким же способом будем подключать остальные страницы.

```javascript
// src/pages/CatalogPage/index.js
export { CatalogPage } from "./CatalogPage.js";
```

Теперь создадим страницу для неизвестного адреса. Открыв старую ссылку или набрав адрес с опечаткой, пользователь увидит объяснение и сможет вернуться на главную.

```javascript
// src/pages/NotFoundPage/NotFoundPage.js
export function NotFoundPage() {
  return `
    <section class="container">
      <h1 data-i18n="notFound.title">Страница не найдена</h1>
      <p data-i18n="notFound.message">Проверьте адрес или вернитесь на главную.</p>
      <a href="/" data-i18n="nav.home">Главная</a>
    </section>
  `;
}
```

Атрибуты `data-i18n` сейчас просто находятся в разметке. Когда дойдём до переводов, по ним JavaScript найдёт нужные элементы.

```javascript
// src/pages/NotFoundPage/index.js
export { NotFoundPage } from "./NotFoundPage.js";
```

Обновим общий файл экспортов страниц.

```javascript
export { HomePage } from "./HomePage/index.js";
export { CatalogPage } from "./CatalogPage/index.js";
export { NotFoundPage } from "./NotFoundPage/index.js";
```

### Подключаем page.js

Откроем терминал в папке проекта и установим роутер.

```bash
npm install page
```

Здесь снова пригодится то, что мы разобрали на лекции 14. Пакет появится в `dependencies`, и Vite сможет найти его по имени `page`.

Начнём с файла `src/router/index.js`.

```javascript
import page from "page";
import { renderPage } from "@/app/index.js";
import {
  CatalogPage,
  HomePage,
  NotFoundPage,
} from "@/pages/index.js";

export function initRouter() {
  page("/", function () {
    renderPage(HomePage());
  });

  page("/catalog", function () {
    renderPage(CatalogPage());
  });

  page("*", function () {
    renderPage(NotFoundPage());
  });

  page();
}
```

Посмотрите на строку `page("/catalog", ...)`. Первый аргумент говорит, для какого адреса нужен обработчик. Во втором аргументе передаём функцию. Когда откроется `/catalog`, роутер вызовет её, а знакомый `renderPage()` вставит HTML в `#route-outlet`.

Маршрут `*` ставим в конце. Если ни один из наших адресов выше не подошёл, этот обработчик покажет `NotFoundPage()`. Последний вызов `page()` запускает роутер и обрабатывает текущий адрес. Поэтому при прямом открытии `/catalog` сразу выбирается каталог. [Документация page.js](https://github.com/visionmedia/page.js/#api)

В `main.js` оставьте сборку `Header()`, `Main()` и `Footer()`. Уберите импорты `HomePage` и `renderPage` из точки входа, добавьте импорт роутера, а после вставки оболочки замените прямой вызов `renderPage(HomePage())` на `initRouter()`.

```javascript
import { initRouter } from "@/router/index.js";
```

Почему именно после вставки оболочки? Когда роутер будет обрабатывать первый адрес, элемент `#route-outlet` уже должен быть в DOM.

### Собираем ссылки через map и join

Пока мы можем проверить каталог, набрав `/catalog` в адресной строке. Теперь дадим пользователю возможность попасть туда прямо из Header.

В прошлой лекции ссылки вели к секциям `#home` и `#features`. Теперь у ссылок будут адреса страниц. Давайте вынесем их в массив. Тогда для каждого пункта у нас есть адрес, подпись и ключ, который позже пригодится в словаре.

Файл `src/components/Header/Header.js`.

```javascript
// src/components/Header/Header.js
import logoUrl from "@/assets/logo.svg";
import "./Header.scss";

const links = [
  { href: "/", key: "nav.home", label: "Главная" },
  { href: "/catalog", key: "nav.catalog", label: "Рецепты" },
];

export function Header() {
  const navigation = links
    .map(function (link) {
      return `
        <a class="header__link" href="${link.href}" data-i18n="${link.key}">
          ${link.label}
        </a>
      `;
    })
    .join("");

  return `
    <header class="header">
      <div class="container header__inner">
        <a class="header__logo" href="/">
          <img class="header__logo-image" src="${logoUrl}" alt="">
          <span>Recipe Explorer</span>
        </a>

        <nav class="header__navigation"
          aria-label="Основная навигация"
          data-i18n-label="nav.label">
          ${navigation}
        </nav>

        <div class="header__settings"></div>
      </div>
    </header>
  `;
}
```

`map()` возвращает массив HTML-строк. В каждой строке находится одна ссылка. `join("")` соединяет их без разделителя. Получившуюся разметку вставляем в `<nav>`.

Адреса, ключи и подписи в этом массиве мы написали сами. Позже для рецептов из внешнего API воспользуемся другим способом. Создадим DOM-элементы и запишем полученный текст через `textContent`.

Проверьте два перехода по ссылкам, кнопки браузера «Назад» и «Вперёд» и какой-нибудь неизвестный адрес. Во вкладке Network удобно включить фильтр `Doc`. При обычном переходе через Header нового HTML-документа там не появится. При обновлении вкладки запрос документа будет, и это нормальное поведение браузера.

### Показываем активную ссылку

Страница уже меняется, но по Header пока нельзя понять, где мы находимся. Выделим ссылку текущего раздела. Если её адрес точно совпадает с открытой страницей, добавим `aria-current="page"`: этот атрибут сообщает вспомогательным технологиям, какая страница открыта. Для цвета используем класс в `Header.scss`:

```scss
.header__link--active {
  color: var(--color-accent);
  font-weight: 700;
}
```

Роутер знает, какой адрес он только что открыл, поэтому обновление ссылок разместим в `src/router/index.js`. Добавьте функцию перед `initRouter()`:

```javascript
function updateActiveLink(activeHref) {
  const links = document.querySelectorAll(".header__link");

  links.forEach(function (link) {
    const href = link.getAttribute("href");
    const isActive = href === activeHref;

    link.classList.toggle("header__link--active", isActive);

    if (isActive && href === window.location.pathname) {
      link.setAttribute("aria-current", "page");
    } else {
      link.removeAttribute("aria-current");
    }
  });
}
```

`classList.toggle()` со вторым аргументом добавляет класс, когда условие истинно, и удаляет, когда оно ложно. Теперь обновим обработчики маршрутов в том же файле. Импорты вверху файла оставьте прежними:

```javascript
export function initRouter() {
  page("/", function () {
    renderPage(HomePage());
    updateActiveLink("/");
  });

  page("/catalog", function () {
    renderPage(CatalogPage());
    updateActiveLink("/catalog");
  });

  page("*", function () {
    renderPage(NotFoundPage());
    updateActiveLink(null);
  });

  page();
}
```

На неизвестном адресе ни один пункт меню не выделяется. При каждом переходе функция снимает старое выделение и ставит новое, в том числе после нажатия «Назад» или «Вперёд». Позже появится адрес отдельного рецепта `/catalog/1`. Он относится к разделу «Рецепты», поэтому пункт каталога останется выделенным цветом. При этом `aria-current="page"` на ссылке `/catalog` не будет: открыта страница рецепта, а не сам каталог.

## Переводим интерфейс

Сейчас русские подписи разбросаны по компонентам. Представьте, что мы добавили английский и хотим поменять язык прямо на странице каталога. Откуда Header узнает, что слово «Рецепты» надо заменить на `Recipes`? Откуда страница узнает, что сообщение о загрузке тоже пора изменить?

Для этого введём ключи. Ключ `nav.catalog` относится к одной и той же ссылке при любом языке, а сам текст берётся из словаря выбранного языка. Библиотека i18next хранит словари и умеет выбирать значение по ключу.

Сначала посмотрим на два небольших фрагмента словарей:

```json
{
  "nav": { "catalog": "Рецепты" },
  "common": { "loading": "Загружаем данные…" }
}
```

```json
{
  "nav": { "catalog": "Recipes" },
  "common": { "loading": "Loading data…" }
}
```

Структура и ключи одинаковые, меняются только значения. Поэтому Header сможет запросить `nav.catalog`, не зная, какой язык сейчас выбран. Ниже запишем полные словари: к этим двум подписям добавятся заголовки страниц, настройки и сообщения для разных состояний загрузки.

```bash
npm install i18next
```

### Готовим словари

Создайте папку `src/i18n/locales`. Для английского используем `en`, для русского - `ru`, для чешского - `cs`. Следующие три блока - содержимое готовых файлов. Во время чтения найдите в каждом знакомые ключи `nav.catalog` и `common.loading`, затем посмотрите, как переведены сообщения об успешной загрузке и ошибке. Разбирать каждую строку словаря отдельно не требуется: принцип у них одинаковый.

Файл `src/i18n/locales/ru.json`.

```json
{
  "nav": {
    "label": "Основная навигация",
    "home": "Главная",
    "catalog": "Рецепты",
    "favorites": "Избранное",
    "about": "О проекте"
  },
  "settings": {
    "language": "Язык",
    "theme": "Тема",
    "system": "Системная",
    "light": "Светлая",
    "dark": "Тёмная"
  },
  "home": {
    "title": "Изучаем рецепты",
    "intro": "Откройте каталог и выберите, что хотите приготовить.",
    "catalogHint": "В каталоге можно открыть любой рецепт.",
    "openCatalog": "Открыть каталог",
    "detailTitle": "Что внутри рецепта",
    "detailHint": "Ингредиенты, время и шаги приготовления."
  },
  "catalog": {
    "title": "Рецепты",
    "empty": "Рецептов пока нет.",
    "shown": "Рецепты загружены."
  },
  "recipe": {
    "title": "Рецепт",
    "cardTime": "Время приготовления:",
    "minutes": "мин",
    "difficulty": "Сложность",
    "ingredients": "Ингредиенты",
    "instructions": "Приготовление",
    "missing": "Рецепт не найден."
  },
  "favorites": {
    "title": "Избранное",
    "empty": "Здесь будут ваши сохранённые рецепты."
  },
  "about": {
    "title": "О проекте",
    "text": "Recipe Explorer - учебное приложение на JavaScript."
  },
  "notFound": {
    "title": "Страница не найдена",
    "message": "Проверьте адрес или вернитесь на главную."
  },
  "common": {
    "loading": "Загружаем данные…",
    "error": "Загрузить данные не удалось. Попробуйте ещё раз."
  },
  "footer": {
    "text": "Учебный Vanilla-проект"
  }
}
```

Файл `src/i18n/locales/en.json`.

```json
{
  "nav": {
    "label": "Main navigation",
    "home": "Home",
    "catalog": "Recipes",
    "favorites": "Favorites",
    "about": "About"
  },
  "settings": {
    "language": "Language",
    "theme": "Theme",
    "system": "System",
    "light": "Light",
    "dark": "Dark"
  },
  "home": {
    "title": "Explore recipes",
    "intro": "Open the catalog and choose what you would like to cook.",
    "catalogHint": "You can open any recipe from the catalog.",
    "openCatalog": "Open the catalog",
    "detailTitle": "Inside each recipe",
    "detailHint": "Ingredients, cooking time and instructions."
  },
  "catalog": {
    "title": "Recipes",
    "empty": "There are no recipes yet.",
    "shown": "Recipes loaded."
  },
  "recipe": {
    "title": "Recipe",
    "cardTime": "Cook time:",
    "minutes": "min",
    "difficulty": "Difficulty",
    "ingredients": "Ingredients",
    "instructions": "Instructions",
    "missing": "Recipe not found."
  },
  "favorites": {
    "title": "Favorites",
    "empty": "Your saved recipes will appear here."
  },
  "about": {
    "title": "About",
    "text": "Recipe Explorer is a JavaScript learning project."
  },
  "notFound": {
    "title": "Page not found",
    "message": "Check the address or go back to the home page."
  },
  "common": {
    "loading": "Loading data…",
    "error": "Could not load the data. Please try again."
  },
  "footer": {
    "text": "A Vanilla JavaScript learning project"
  }
}
```

Файл `src/i18n/locales/cs.json`.

```json
{
  "nav": {
    "label": "Hlavní navigace",
    "home": "Úvod",
    "catalog": "Recepty",
    "favorites": "Oblíbené",
    "about": "O projektu"
  },
  "settings": {
    "language": "Jazyk",
    "theme": "Motiv",
    "system": "Systémový",
    "light": "Světlý",
    "dark": "Tmavý"
  },
  "home": {
    "title": "Objevujte recepty",
    "intro": "Otevřete katalog a vyberte si, co si chcete uvařit.",
    "catalogHint": "V katalogu můžete otevřít kterýkoli recept.",
    "openCatalog": "Otevřít katalog",
    "detailTitle": "Co najdete v receptu",
    "detailHint": "Ingredience, doba vaření a postup."
  },
  "catalog": {
    "title": "Recepty",
    "empty": "Zatím tu nejsou žádné recepty.",
    "shown": "Recepty byly načteny."
  },
  "recipe": {
    "title": "Recept",
    "cardTime": "Doba vaření:",
    "minutes": "min",
    "difficulty": "Obtížnost",
    "ingredients": "Ingredience",
    "instructions": "Postup",
    "missing": "Recept nebyl nalezen."
  },
  "favorites": {
    "title": "Oblíbené",
    "empty": "Zde se zobrazí uložené recepty."
  },
  "about": {
    "title": "O projektu",
    "text": "Recipe Explorer je výuková aplikace v JavaScriptu."
  },
  "notFound": {
    "title": "Stránka nebyla nalezena",
    "message": "Zkontrolujte adresu nebo se vraťte na úvodní stránku."
  },
  "common": {
    "loading": "Načítání dat…",
    "error": "Data se nepodařilo načíst. Zkuste to znovu."
  },
  "footer": {
    "text": "Výukový projekt ve Vanilla JavaScriptu"
  }
}
```

Словари содержат текст интерфейса: заголовки, подписи и сообщения. Число минут приготовления приходит из API и может меняться от рецепта к рецепту. Мы покажем его рядом с переведённой подписью и единицей измерения, а в сам текст перевода число вставлять не будем.

### Инициализируем i18next и обновляем текст

Создадим `src/i18n/index.js`.

```javascript
// src/i18n/index.js
import i18next from "i18next";
import cs from "./locales/cs.json";
import en from "./locales/en.json";
import ru from "./locales/ru.json";

const languageKey = "recipe-explorer-language";
const languages = ["en", "ru", "cs"];

export async function initI18n() {
  const savedLanguage = localStorage.getItem(languageKey);
  const language = languages.includes(savedLanguage) ? savedLanguage : "ru";

  await i18next.init({
    lng: language,
    fallbackLng: "en",
    supportedLngs: languages,
    resources: {
      en: { translation: en },
      ru: { translation: ru },
      cs: { translation: cs },
    },
  });

  document.documentElement.lang = i18next.resolvedLanguage;
}

export function translateInterface(root = document) {
  root.querySelectorAll("[data-i18n]").forEach(function (element) {
    const key = element.dataset.i18n;
    element.textContent = i18next.t(key);
  });

  root.querySelectorAll("[data-i18n-label]").forEach(function (element) {
    element.setAttribute("aria-label", i18next.t(element.dataset.i18nLabel));
  });
}

export function initLanguageSwitcher() {
  const select = document.querySelector("#language-select");
  select.value = i18next.resolvedLanguage;

  select.addEventListener("change", async function () {
    await i18next.changeLanguage(select.value);
    const language = i18next.resolvedLanguage;

    localStorage.setItem(languageKey, language);
    document.documentElement.lang = language;
    translateInterface();
  });
}
```

`lng` задаёт язык при запуске. Мы читаем его из `localStorage`, а при первом открытии используем русский. `fallbackLng` задаёт запасной язык для строк с отсутствующим переводом. Это две разные настройки: можно открыть приложение по-русски и получить английскую подпись для одного ещё не переведённого ключа.

`translateInterface()` находит элементы с `data-i18n`, запрашивает текст через `t()` и записывает его в `textContent`. Помечайте таким атрибутом сам элемент с текстом. Если поставить его на весь Header, запись в `textContent` заменит всё его содержимое. Для доступного названия навигации отдельно переводим `aria-label`.

При смене языка `changeLanguage()` возвращает Promise, поэтому сначала дожидаемся его завершения и затем обновляем видимый интерфейс. Атрибут `lang` на `<html>` сообщает браузеру и вспомогательным технологиям, на каком языке интерфейс. [API i18next](https://www.i18next.com/overview/api)

### Добавляем выбор языка в Header

Откройте `Header.js`. Вместо пустого `.header__settings` поставьте этот блок.

```html
<div class="header__settings">
  <label for="language-select">
    <span data-i18n="settings.language">Язык</span>
    <select id="language-select">
      <option value="ru" lang="ru">Русский</option>
      <option value="en" lang="en">English</option>
      <option value="cs" lang="cs">Čeština</option>
    </select>
  </label>
</div>
```

Названия языков написаны так, как их называют сами носители. Даже если пользователь пока не понимает язык интерфейса, он сможет найти в списке свой.

Добавьте `data-i18n="footer.text"` на абзац с текстом «Учебный Vanilla-проект» в `Footer.js`. Год по-прежнему вычисляет сам компонент.

Откройте `HomePage.js` и обновите разметку. Стили `HomePage.scss` уже есть с прошлой лекции.

```javascript
// src/pages/HomePage/HomePage.js
import "./HomePage.scss";

export function HomePage() {
  return `
    <section class="home-page" id="home">
      <div class="container">
        <div class="hero">
          <p class="hero__eyebrow">Vanilla JavaScript + Vite</p>
          <h1 class="hero__title" data-i18n="home.title">Изучаем рецепты</h1>
          <p class="hero__text" data-i18n="home.intro">
            Откройте каталог и выберите, что хотите приготовить.
          </p>
        </div>

        <div class="features">
          <article class="feature-card">
            <h2 data-i18n="nav.catalog">Рецепты</h2>
            <p data-i18n="home.catalogHint">В каталоге можно открыть любой рецепт.</p>
            <a href="/catalog" data-i18n="home.openCatalog">Открыть каталог</a>
          </article>
          <article class="feature-card">
            <h2 data-i18n="home.detailTitle">Что внутри рецепта</h2>
            <p data-i18n="home.detailHint">Ингредиенты, время и шаги приготовления.</p>
          </article>
        </div>
      </div>
    </section>
  `;
}
```

В `main.js` импортируем `initI18n`, `initLanguageSwitcher` и `translateInterface`. После создания оболочки и перед запуском роутера добавляем эти вызовы.

```javascript
await initI18n();
translateInterface();
initLanguageSwitcher();
initRouter();
```

В роутере теперь удобно собрать повторяющуюся работу в одной функции. Добавьте импорт `translateInterface` из `@/i18n/index.js` и замените отдельные вызовы `renderPage(...)` и `updateActiveLink(...)` на `showPage(HomePage, "/")`, `showPage(CatalogPage, "/catalog")` и `showPage(NotFoundPage, null)`.

```javascript
function showPage(Page, activeHref) {
  renderPage(Page());
  const outlet = document.querySelector("#route-outlet");
  translateInterface(outlet);
  updateActiveLink(activeHref);
}
```

Посмотрите на порядок. Вначале появляются DOM-элементы новой страницы, затем мы переводим их и выделяем нужную ссылку. При смене языка уже открытая страница остаётся в том же контейнере и получает новый текст. За счёт этого переключатель языка работает и на главной, и на странице неизвестного адреса.

Проверьте, как меняются навигация, главная и Footer. Перезагрузите страницу и убедитесь, что приложение восстановило выбранный язык.

## Загружаем рецепты через Axios

Теперь адрес `/catalog` открывается как отдельный экран. Пока его содержимое можно было целиком написать вручную. Но реальный список рецептов приходит с сервера.

На лекции 12 мы запрашивали те же рецепты через `fetch`. Там надо было проверить `response.ok` и отдельно вызвать `response.json()`. Здесь покажем Axios и посмотрим, какие шаги меняются.

```bash
npm install axios
```

### Создаём HTTP-клиент

Файл `src/api/httpClient.js`.

```javascript
// src/api/httpClient.js
import axios from "axios";

export const httpClient = axios.create({
  baseURL: "https://dummyjson.com",
  timeout: 8000,
});
```

У списка и деталей рецепта один базовый адрес. Мы задаём его один раз при создании клиента, а в запросах указываем конкретный путь.

`timeout` измеряется в миллисекундах. Если запрос не успел завершиться за восемь секунд, обработаем ошибку и покажем пользователю понятное сообщение. [Создание экземпляра Axios](https://axios-http.com/docs/instance)

### Пишем запрос списка и одного рецепта

Файл `src/api/recipesApi.js`.

```javascript
// src/api/recipesApi.js
import { httpClient } from "./httpClient.js";

export async function getRecipes() {
  const response = await httpClient.get("/recipes", {
    params: { limit: 12 },
  });

  return response.data.recipes;
}

export async function getRecipe(id) {
  const response = await httpClient.get(`/recipes/${id}`);

  return response.data;
}
```

`params: { limit: 12 }` добавляет к запросу `?limit=12`. Откройте вкладку Network и проверьте это после запуска каталога. Обратите внимание на ответы: список приходит в поле `recipes` внутри объекта, а запрос по `id` возвращает сразу объект одного рецепта. [Документация DummyJSON Recipes](https://dummyjson.com/docs/recipes)

У Axios данные ответа доступны в `response.data`. При настройках по умолчанию ответ с HTTP-ошибкой, например `404`, переведёт выполнение в `catch`. Нам пригодится статус ошибки, когда пользователь откроет ссылку на рецепт с неизвестным `id`.

Этот модуль возвращает данные. Подписи, вывод карточек и сообщения об ошибках будут на уровне страницы.

```javascript
// src/api/index.js
export { getRecipe, getRecipes } from "./recipesApi.js";
```

### Создаём карточку из данных API

Теперь посмотрим, что у нас есть после запроса. Для каждого рецепта приходят `id`, `name`, `image` и `cookTimeMinutes`. Количество объектов заранее может отличаться. На каждый объект создадим одну карточку.

Файл `src/components/RecipeCard/RecipeCard.js`.

```javascript
// src/components/RecipeCard/RecipeCard.js
export function createRecipeCard(recipe) {
  const card = document.createElement("li");
  card.className = "recipe-card";

  const heading = document.createElement("h2");
  const link = document.createElement("a");
  link.href = `/catalog/${encodeURIComponent(recipe.id)}`;
  link.textContent = recipe.name;
  heading.append(link);

  const image = document.createElement("img");
  image.src = recipe.image;
  image.alt = "";
  image.loading = "lazy";

  const cookTime = document.createElement("p");
  const timeLabel = document.createElement("span");
  timeLabel.dataset.i18n = "recipe.cardTime";

  const timeUnit = document.createElement("span");
  timeUnit.dataset.i18n = "recipe.minutes";

  cookTime.append(timeLabel, ` ${recipe.cookTimeMinutes} `, timeUnit);

  card.append(image, heading, cookTime);
  return card;
}
```

В Header функция `map()` возвращала строки, которые мы соединяли через `join("")`. Здесь функция `createRecipeCard()` сразу возвращает DOM-элемент. Если в названии рецепта встретится текст с угловыми скобками, `textContent` покажет их буквами и знаками на экране. Браузер не станет разбирать название как HTML-разметку.

Время приготовления состоит из трёх частей: переводимая подпись, число из API и переводимая единица измерения. `append()` добавляет число как обычный текст. При смене языка обновятся два `span`, а число останется прежним.

Маршрут ссылки строим по `recipe.id`. Именно этот идентификатор мы потом прочитаем из URL и передадим в запрос деталей.

Добавьте два экспорта по уже знакомой схеме.

```javascript
// src/components/RecipeCard/index.js
export { createRecipeCard } from "./RecipeCard.js";
```

```javascript
// Добавить в src/components/index.js
export { createRecipeCard } from "./RecipeCard/index.js";
```

### Отображаем каталог

Вернёмся в `src/pages/CatalogPage/CatalogPage.js`. Шаблон страницы создаст заголовок, место для статуса и список. Как только роутер вставит шаблон в DOM, можно вызвать `loadCatalog()`.

```javascript
// src/pages/CatalogPage/CatalogPage.js
import { getRecipes } from "@/api/index.js";
import { createRecipeCard } from "@/components/index.js";
import { translateInterface } from "@/i18n/index.js";

export function CatalogPage() {
  return `
    <section class="container recipe-page" data-catalog>
      <h1 data-i18n="catalog.title">Рецепты</h1>
      <p role="status" data-catalog-status data-i18n="common.loading"></p>
      <ul class="recipe-list" data-recipe-list></ul>
    </section>
  `;
}

export async function loadCatalog() {
  const section = document.querySelector("[data-catalog]");
  const status = section.querySelector("[data-catalog-status]");
  const list = section.querySelector("[data-recipe-list]");

  try {
    const recipes = await getRecipes();

    if (!section.isConnected) {
      return;
    }

    const cards = recipes.map(createRecipeCard);
    list.replaceChildren(...cards);

    if (recipes.length === 0) {
      status.dataset.i18n = "catalog.empty";
    } else {
      status.dataset.i18n = "catalog.shown";
    }
  } catch {
    if (!section.isConnected) {
      return;
    }

    status.dataset.i18n = "common.error";
  }

  translateInterface(section);
}
```

Разберём одну строку.

```javascript
const cards = recipes.map(createRecipeCard);
```

Если API вернул 12 рецептов, здесь получится массив из 12 элементов `li`. Метод `replaceChildren(...cards)` принимает эти элементы по отдельности и вставляет в список. Если передать ему пустой массив с оператором `...`, в списке не останется ни одного элемента.

Пока запрос выполняется, видна загрузка. Успешный ответ может содержать карточки или пустой массив. Ошибка запроса попадает в `catch`. Это три разных ситуации, поэтому пользователь видит три разных сообщения.

Проверка `section.isConnected` нужна, если пользователь ушёл с каталога раньше, чем пришёл ответ. Старый раздел уже удалён из DOM. Мы завершаем его работу, чтобы поздний ответ не обновлял экран, с которого пользователь ушёл.

Измените экспорт в `src/pages/CatalogPage/index.js` и строку каталога в `src/pages/index.js`, чтобы наружу выходили обе функции.

```javascript
// src/pages/CatalogPage/index.js
export { CatalogPage, loadCatalog } from "./CatalogPage.js";
```

Чтобы проверить результат уже сейчас, добавьте `loadCatalog` в импорт из `@/pages/index.js` в роутере. В обработчике `/catalog` вызовите её сразу после `showPage(CatalogPage, "/catalog")`. Так скрипт найдёт в DOM список, который надо заполнить.

### Какие данные переводим

Откройте рецепт, например пиццу Margherita. Название, ингредиенты, инструкция и значения вроде `Easy` и `Italian` приходят из DummyJSON. Показываем их в том виде, в котором их вернул API.

Из словаря берём подписи «Рецепты», «Время приготовления», «Сложность», «Ингредиенты», «Приготовление» и сообщения о состоянии экрана. Число `cookTimeMinutes` остаётся тем же, а подпись и сокращение единицы измерения берутся из словаря.

Теперь понятно, зачем мы помечали подписи через `data-i18n`. Если человек переключит язык на уже открытом рецепте, обновятся тексты интерфейса. Запрос к API при этом не повторяется, и адрес рецепта остаётся прежним.

## Открываем рецепт по id

В каталоге каждая ссылка ведёт по адресу вида `/catalog/1` или `/catalog/12`. Шаблон маршрута `/catalog/:id` подходит для обоих вариантов. `page.js` выделяет часть адреса после `/catalog/` и передаёт её в `context.params.id`.

Сначала создадим страницу деталей. Пока рецепт загружается, она показывает сообщение о загрузке. Когда ответ пришёл, заполняем подготовленные элементы. Два списка в ответе, `ingredients` и `instructions`, удобно разобрать одним способом.

Файл `src/pages/RecipePage/RecipePage.js`.

```javascript
// src/pages/RecipePage/RecipePage.js
import { getRecipe } from "@/api/index.js";
import { translateInterface } from "@/i18n/index.js";

export function RecipePage() {
  return `
    <section class="container recipe-page" data-recipe>
      <h1 data-recipe-title data-i18n="recipe.title">Рецепт</h1>
      <p role="status" data-recipe-status data-i18n="common.loading"></p>

      <div data-recipe-content hidden>
        <p>
          <span data-i18n="recipe.cardTime">Время приготовления:</span>
          <span data-recipe-time></span>
          <span data-i18n="recipe.minutes">мин</span>
        </p>
        <p>
          <span data-i18n="recipe.difficulty">Сложность</span>
          <span data-recipe-difficulty></span>
        </p>

        <h2 data-i18n="recipe.ingredients">Ингредиенты</h2>
        <ul data-ingredients></ul>
        <h2 data-i18n="recipe.instructions">Приготовление</h2>
        <ol data-instructions></ol>
      </div>

      <a href="/catalog" data-i18n="nav.catalog">Рецепты</a>
    </section>
  `;
}

function renderTextList(list, items) {
  const elements = items.map(function (item) {
    const element = document.createElement("li");
    element.textContent = item;
    return element;
  });

  list.replaceChildren(...elements);
}

function showRecipe(section, recipe) {
  const title = section.querySelector("[data-recipe-title]");
  const time = section.querySelector("[data-recipe-time]");

  title.removeAttribute("data-i18n");
  title.textContent = recipe.name;

  time.textContent = recipe.cookTimeMinutes;

  section.querySelector("[data-recipe-difficulty]").textContent = recipe.difficulty;
  renderTextList(section.querySelector("[data-ingredients]"), recipe.ingredients);
  renderTextList(section.querySelector("[data-instructions]"), recipe.instructions);
  section.querySelector("[data-recipe-content]").hidden = false;
}

export async function loadRecipe(id) {
  const section = document.querySelector("[data-recipe]");
  const status = section.querySelector("[data-recipe-status]");

  if (!/^[1-9]\d*$/.test(id)) {
    status.dataset.i18n = "recipe.missing";
    translateInterface(section);
    return;
  }

  try {
    const recipe = await getRecipe(id);

    if (!section.isConnected) {
      return;
    }

    showRecipe(section, recipe);
    status.hidden = true;
  } catch (error) {
    if (!section.isConnected) {
      return;
    }

    status.dataset.i18n = error.response?.status === 404
      ? "recipe.missing"
      : "common.error";
  }

  translateInterface(section);
}
```

Обратите внимание на заголовок. Сначала в нём находится интерфейсная подпись «Рецепт». После загрузки ставим название из API через `textContent` и убираем у заголовка `data-i18n`. Иначе при смене языка функция перевода снова поставила бы туда общее слово «Рецепт».

Если адрес выглядит как `/catalog/abc`, сразу показываем сообщение. В нашем каталоге идентификатор рецепта - целое положительное число. Если адрес выглядит правильно, но сервер отвечает `404`, показываем то же сообщение. Адрес `/somewhere` попадёт в другой обработчик и откроет общую страницу `NotFoundPage()`.

```javascript
// src/pages/RecipePage/index.js
export { RecipePage, loadRecipe } from "./RecipePage.js";
```

### Добавляем страницу избранного

В стартере подготовим маршрут и пустое состояние. Когда будете делать свой проект, здесь можно сохранить выбранные объекты или их идентификаторы в `localStorage` и восстановить список после перезагрузки.

```javascript
// src/pages/FavoritesPage/FavoritesPage.js
export function FavoritesPage() {
  return `
    <section class="container recipe-page">
      <h1 data-i18n="favorites.title">Избранное</h1>
      <p data-i18n="favorites.empty">Здесь будут ваши сохранённые рецепты.</p>
      <a href="/catalog" data-i18n="nav.catalog">Рецепты</a>
    </section>
  `;
}
```

```javascript
// src/pages/FavoritesPage/index.js
export { FavoritesPage } from "./FavoritesPage.js";
```

### Собираем маршруты

Обновим `src/pages/index.js`.

```javascript
// src/pages/index.js
export { HomePage } from "./HomePage/index.js";
export { CatalogPage, loadCatalog } from "./CatalogPage/index.js";
export { RecipePage, loadRecipe } from "./RecipePage/index.js";
export { FavoritesPage } from "./FavoritesPage/index.js";
export { NotFoundPage } from "./NotFoundPage/index.js";
```

Теперь в `src/router/index.js` можем связать каждый адрес с нужным экраном.

```javascript
// src/router/index.js
import page from "page";
import { renderPage } from "@/app/index.js";
import { translateInterface } from "@/i18n/index.js";
import {
  CatalogPage,
  FavoritesPage,
  HomePage,
  NotFoundPage,
  RecipePage,
  loadCatalog,
  loadRecipe,
} from "@/pages/index.js";

function updateActiveLink(activeHref) {
  const links = document.querySelectorAll(".header__link");

  links.forEach(function (link) {
    const href = link.getAttribute("href");
    const isActive = href === activeHref;

    link.classList.toggle("header__link--active", isActive);

    if (isActive && href === window.location.pathname) {
      link.setAttribute("aria-current", "page");
    } else {
      link.removeAttribute("aria-current");
    }
  });
}

function showPage(Page, activeHref) {
  renderPage(Page());
  const outlet = document.querySelector("#route-outlet");
  translateInterface(outlet);
  updateActiveLink(activeHref);
}

export function initRouter() {
  page("/", function () {
    showPage(HomePage, "/");
  });

  page("/catalog", function () {
    showPage(CatalogPage, "/catalog");
    loadCatalog();
  });

  page("/catalog/:id", function (context) {
    showPage(RecipePage, "/catalog");
    loadRecipe(context.params.id);
  });

  page("/favorites", function () {
    showPage(FavoritesPage, "/favorites");
  });

  page("*", function () {
    showPage(NotFoundPage, null);
  });

  page();
}
```

Когда вы открываете `/catalog/1`, роутер сначала показывает шаблон страницы рецепта. Только затем выполняется запрос и заполняются элементы внутри этого шаблона. Такой порядок позволяет сразу увидеть начало страницы и сообщение о загрузке.

На странице рецепта выделен пункт «Рецепты»: адрес рецепта отличается от `/catalog`, но относится к этому разделу. `aria-current="page"` в этом случае не ставится. При переходе в избранное выделение переходит на «Избранное». На неизвестном адресе выделение снимается со всех ссылок.

Добавьте в массив `links` в Header третий пункт `{ href: "/favorites", key: "nav.favorites", label: "Избранное" }`. Ссылку на `/about` добавим во время самостоятельной практики.

## Добавляем светлую, тёмную и системную тему

Мы уже умеем сохранять тему в `localStorage` из лекции 9. Здесь появится ещё один вариант. Пользователь может выбрать светлую или тёмную тему явно, а может попросить сайт следовать настройке устройства.

Вспомним, почему на лекции 14 мы вынесли цвета в CSS-переменные. Если изменить `--color-background`, новый цвет получат все элементы, которые используют `var(--color-background)`. Поэтому при переключении темы достаточно обновить атрибут на `<html>`.

### Настраиваем CSS

Допишите в `src/styles/global.scss` после блока светлых переменных.

```scss
:root {
  color-scheme: light;
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --color-background: #111827;
  --color-surface: #1f2937;
  --color-text: #f3f4f6;
  --color-muted: #cbd5e1;
  --color-accent: #c4b5fd;
  --color-border: #475569;
}
```

`color-scheme` помогает браузеру подобрать подходящий вид встроенных элементов, в том числе выпадающих списков. В `Header.scss` замените белый фон `.header` на `background-color: var(--color-surface);`. Иначе фон страницы поменяется, а верхняя панель останется белой.

Добавьте стили для переключателей в тот же файл.

```scss
.header__inner,
.header__navigation,
.header__settings {
  flex-wrap: wrap;
}

.header__settings {
  display: flex;
  gap: 12px;
}

.header__settings label {
  display: flex;
  align-items: center;
  gap: 6px;
}
```

### Подключаем выбор темы

Внутрь `.header__settings` после выбора языка добавьте ещё один `label`.

```html
<label for="theme-select">
  <span data-i18n="settings.theme">Тема</span>
  <select id="theme-select">
    <option value="system" data-i18n="settings.system">Системная</option>
    <option value="light" data-i18n="settings.light">Светлая</option>
    <option value="dark" data-i18n="settings.dark">Тёмная</option>
  </select>
</label>
```

Файл `src/theme/index.js`.

```javascript
// src/theme/index.js
const themeKey = "recipe-explorer-theme";
const themes = ["system", "light", "dark"];
const darkScheme = window.matchMedia("(prefers-color-scheme: dark)");

function applyTheme(preference) {
  let theme = preference;

  if (preference === "system") {
    theme = darkScheme.matches ? "dark" : "light";
  }

  document.documentElement.dataset.theme = theme;
}

export function initThemeSwitcher() {
  const select = document.querySelector("#theme-select");
  const savedTheme = localStorage.getItem(themeKey);
  let preference = themes.includes(savedTheme) ? savedTheme : "system";

  select.value = preference;
  applyTheme(preference);

  select.addEventListener("change", function () {
    preference = select.value;
    localStorage.setItem(themeKey, preference);
    applyTheme(preference);
  });

  darkScheme.addEventListener("change", function () {
    if (preference === "system") {
      applyTheme(preference);
    }
  });
}
```

В хранилище записываем то, что выбрал пользователь. Если он выбрал `system`, там так и останется `system`. При этом на `<html>` будет конкретная тема `dark` или `light`, которую в данный момент предпочитает устройство. Когда системная настройка меняется, обработчик применяет её только в режиме `system`. [Системная цветовая схема в MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme)

Переключите тему на странице рецепта. Запрос к API уже завершился, DOM на месте, меняются только цвета. Это тот же принцип, который мы заложили в лекции 14, когда отделили общую оболочку от содержимого текущей страницы.

## Собираем проект и проверяем результат

### Стили каталога

Для двух страниц с рецептами пригодятся общие стили. Создайте `src/styles/recipes.scss`.

```scss
// src/styles/recipes.scss
.recipe-page {
  padding-block: 36px;
}

.recipe-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
  gap: 16px;
  padding: 0;
  list-style: none;
}

.recipe-card {
  padding: 16px;
  border: 1px solid var(--color-border);
  border-radius: 12px;
  background-color: var(--color-surface);
}

.recipe-card img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 8px;
}

.recipe-page a,
.feature-card a {
  text-decoration: underline;
}
```

### Итоговый main.js

Теперь посмотрим, что осталось в точке входа. Здесь мы собираем оболочку, подключаем её настройки и запускаем роутер. Запросы выполняются на тех страницах, которым нужны данные.

```javascript
// src/main.js
import "@/styles/global.scss";
import "@/styles/recipes.scss";

import { Footer, Header, Main } from "@/components/index.js";
import {
  initI18n,
  initLanguageSwitcher,
  translateInterface,
} from "@/i18n/index.js";
import { initRouter } from "@/router/index.js";
import { initThemeSwitcher } from "@/theme/index.js";

const appElement = document.querySelector("#app");

appElement.innerHTML = `
  ${Header()}
  ${Main()}
  ${Footer()}
`;

initThemeSwitcher();

await initI18n();
translateInterface();
initLanguageSwitcher();

initRouter();
```

Обратите внимание, что `initRouter()` идёт последним. К этому моменту в DOM уже есть контейнер для страницы, а словари готовы к первому вызову `t()`.

При открытии каталога сначала появится сообщение о загрузке, затем карточки. Проверьте и менее очевидные сценарии:

1. Откройте каталог, затем любой рецепт. Проверьте выделение ссылки «Рецепты» и нажмите «Назад» и «Вперёд»: выделение должно соответствовать открытому разделу.
2. На странице рецепта смените язык. Должны поменяться подписи, а название и ингредиенты останутся в оригинале. Во вкладке Network нового запроса рецепта быть не должно.
3. Переключите тему и обновите страницу. Язык и тема должны восстановиться.
4. Откройте `/catalog/999999`. Должно появиться сообщение «Рецепт не найден». По адресу `/unknown` должна открыться общая страница для неизвестного адреса.
5. В DevTools временно включите `Offline` и перейдите на загружаемую страницу. Проверьте сообщение об ошибке, затем верните сетевой режим.
6. Включите замедление сети, начните загрузку каталога и сразу уйдите на главную. Когда ответ придёт, он не должен перекрыть главную страницу.

После этого выполните команды, знакомые по лекции 14, и повторите основные переходы уже на собранной версии.

```bash
npm run build
npm run preview
```

При публикации отдельно проверим прямую ссылку на вложенный адрес. При переходе из Header роутер уже запущен, а при прямом открытии `/catalog/1` первым отвечает хостинг. Ему нужно отдать входной `index.html` для клиентского маршрута. Настройку и повторную проверку сделаем на лекции 16. [Настройка сервера для page.js](https://github.com/visionmedia/page.js/#server-configuration)

## Самостоятельная практика

Добавьте страницу «О проекте». В готовом приложении уже есть все механизмы, которые понадобятся для этой задачи.

1. Создайте `AboutPage()` в `src/pages/AboutPage/AboutPage.js`. Добавьте заголовок и короткое описание. Ключи `about.title` и `about.text` уже есть во всех словарях.
2. Добавьте свой блок на странице. Например, небольшой список того, чему вы научились в проекте. Выберите ключи для новых подписей и добавьте их в словари.
3. Сделайте локальный `AboutPage/index.js` и добавьте экспорт в `pages/index.js`.
4. Зарегистрируйте `/about` в роутере перед `*` через `showPage(AboutPage, "/about")` и добавьте пункт «О проекте» в массив ссылок Header.
5. Откройте страницу через ссылку и напрямую по адресу. Проверьте переход назад, все три языка и обе цветовые темы.

### Как устроен проект после практики

```text
src/
├── api/
│   ├── httpClient.js
│   ├── recipesApi.js
│   └── index.js
├── app/
│   ├── renderPage.js
│   └── index.js
├── assets/
│   └── logo.svg
├── components/
│   ├── Header/
│   ├── Main/
│   ├── Footer/
│   ├── RecipeCard/
│   └── index.js
├── i18n/
│   ├── locales/
│   │   ├── cs.json
│   │   ├── en.json
│   │   └── ru.json
│   └── index.js
├── pages/
│   ├── HomePage/
│   ├── CatalogPage/
│   ├── RecipePage/
│   ├── FavoritesPage/
│   ├── AboutPage/
│   ├── NotFoundPage/
│   └── index.js
├── router/
│   └── index.js
├── styles/
│   ├── _reset.scss
│   ├── _variables.scss
│   ├── global.scss
│   └── recipes.scss
├── theme/
│   └── index.js
└── main.js
```

## Проект на каникулы

Сегодня мы собрали приложение с рецептами, чтобы увидеть всю цепочку на одном примере. Теперь выберите собственную тему для сайта: книги, фильмы, игры, мероприятия или другую область, для которой вы нашли подходящий API. Вы можете опереться на структуру этого проекта, но страницы, оформление и сценарии должны соответствовать вашей теме. Данные API, например названия и описания, оставляйте в том языке, в котором их возвращает сервис. Переводите интерфейс сайта.

Перед началом проверьте API: он должен работать по HTTPS, разрешать запросы из браузера и предоставлять данные, которых хватит для списка и отдельной страницы. Если для запросов требуется секретный ключ, такой API нельзя подключать напрямую из Vite-приложения. Согласуйте выбранный API и тему проекта до того, как начнёте делать страницы.

### Что должно работать к следующей встрече

1. Создайте не менее пяти маршрутов, включая страницу отдельного объекта с `:id` и страницу для неизвестного адреса. Переходы по ссылкам, кнопки «Назад» и «Вперёд» должны показывать правильную страницу и активный пункт меню.
2. Получайте данные через Axios. Покажите список и страницу отдельного объекта, а также состояния загрузки, пустого результата и ошибки. Добавьте поиск или фильтр и отражайте его значение в URL, чтобы ссылкой на выбранный результат можно было поделиться.
3. Переведите интерфейс минимум на два языка через JSON-словари и i18next. Сохраняйте выбранный язык, предусмотрите запасной язык. Данные из API переводить не требуется, если сервис не предоставляет локализованную версию.
4. Добавьте тему `system`, `light`, `dark` и сохраняйте выбор. Сохраните в `localStorage` ещё одно полезное для вашего сайта состояние, например избранные объекты. Добавьте форму с валидацией: её назначение выбирайте под тему проекта.
5. Проверьте сайт на узком экране, выполните `npm run build` и напишите README с описанием проекта и инструкцией запуска. Не добавляйте секретные ключи в репозиторий или клиентский код.

Работайте поэтапно. За первую неделю определите тему, API, дизайн и маршруты; откройте все страницы хотя бы с временным содержимым. За вторую подключите данные, поиск или фильтр, форму и состояния интерфейса. На третьей неделе закончите переводы и темы, проверьте мобильную версию, исправьте ошибки и соберите проект. На лекции 16 мы возьмём готовую сборку и разберём публикацию.

## Что важно унести с лекции

Откройте любой рецепт и попробуйте объяснить весь путь своими словами. Ссылка содержит `id`, роутер передаёт этот `id` странице, страница загружает рецепт, а JavaScript заполняет подготовленные элементы. Если поменять язык, обновятся тексты из словарей. Если поменять тему, CSS получит другие значения переменных. Эти три действия происходят в одном приложении и используют одну и ту же оболочку из лекции 14.

## Полезные ссылки

- [page.js](https://github.com/visionmedia/page.js/)
- [Axios](https://axios-http.com/docs/instance)
- [i18next](https://www.i18next.com/overview/api)
- [DummyJSON Recipes](https://dummyjson.com/docs/recipes)
- [History API на Доке](https://doka.guide/js/window-history/)
