# Лекция 12. HTTP, Fetch API и JSON: работа с сервером

![](./images/API.avif)

## Цели лекции

После лекции вы сможете:

- объяснить роли клиента, сервера и API;
- описать структуру HTTP-запроса и HTTP-ответа;
- выбирать подходящий HTTP-метод;
- понимать назначение URL, headers и body;
- отправлять запросы через `fetch()`;
- работать с объектом `Response`;
- проверять `response.ok` и `response.status`;
- получать данные через `response.json()`;
- отправлять JSON через `JSON.stringify()`;
- различать HTTP-ошибку, сетевую ошибку и отмену запроса;
- собирать query params через `URLSearchParams`;
- понимать CORS на базовом уровне;
- загружать данные и безопасно отображать их на странице.

## От `fakeRequest()` к настоящему серверу

В прошлой лекции мы использовали учебную функцию:

```javascript
fakeRequest(data, delay, shouldFail)
```

Она имитировала ожидание и возвращала Promise:

```javascript
const message = await fakeRequest(
  "Ready",
  1000
);
```

Теперь вместо искусственной задержки будет настоящий сетевой запрос:

```javascript
const response = await fetch(
  "https://dummyjson.com/recipes/1"
);
```

Обе функции возвращают Promise:

```text
fakeRequest() -> Promise с искусственными данными
fetch()       -> Promise с ответом сервера
```

Главная задача этой лекции - понять, что происходит между вызовом `fetch()` и получением готовых данных.

## Клиент, сервер и API

Перед изучением `fetch()` нужно понять, с кем именно общается браузер и почему для получения данных вообще требуется сеть.

Когда пользователь видит страницу с рецептами, ему может казаться, что все данные уже находятся внутри сайта. На практике **frontend** часто получает только **HTML**, **CSS** и **JavaScript**, а сами рецепты загружает отдельно с сервера.

Например, пользователь вводит в поиск слово `pizza` и нажимает кнопку. После этого происходит не мгновенный поиск внутри HTML, а целая последовательность действий:

```text
пользователь вводит pizza
-> JavaScript получает значение input
-> браузер отправляет запрос
-> сервер ищет подходящие рецепты
-> сервер формирует ответ
-> браузер получает ответ
-> JavaScript читает данные
-> frontend создаёт карточки
```

Эта модель называется клиент-серверной.

### Что такое клиент

Клиент - это программа, которая обращается к серверу и использует полученный результат.

Клиентом может быть:

- браузер;
- мобильное приложение;
- desktop-приложение;
- другая серверная программа;
- устройство, подключённое к сети.

В рамках этого курса клиентом будет браузер. Именно в браузере выполняется наш frontend-код.

Frontend отвечает за то, что происходит на стороне пользователя:

- показывает HTML-интерфейс;
- применяет CSS;
- выполняет JavaScript;
- обрабатывает клики и ввод;
- проверяет данные формы для удобства пользователя;
- отправляет запросы;
- получает ответы;
- создаёт и обновляет DOM.

Рассмотрим кнопку:

```html
<button id="load-recipes" type="button">
  Load recipes
</button>
```

После клика frontend может отправить запрос:

```javascript
request("https://dummyjson.com/recipes");
```

Кнопка находится на клиенте. Обработчик события выполняется на клиенте. `request()` вызывается на клиенте. Но сами данные рецептов находятся не в кнопке и не в DOM. Их возвращает внешний сервер.

Важно:

> Клиент запрашивает данные и отображает их, но не должен напрямую подключаться к базе данных сервера.

Если браузеру разрешить прямой доступ к базе данных, пользователь сможет обойти интерфейс и попытаться выполнить произвольную операцию. Поэтому между **frontend** и базой данных находится серверная логика.

### Что такое сервер

Слово "сервер" используют в двух близких значениях. Сервером могут называть:

1. Компьютер, на котором запущено серверное приложение.
2. Саму программу, которая принимает запросы и возвращает ответы.

Для frontend-разработчика важнее второе значение. Серверное приложение постоянно ожидает входящие запросы. Когда запрос приходит, сервер определяет:

- по какому адресу пришёл запрос;
- какой HTTP-метод использован;
- какие headers были переданы;
- есть ли body;
- разрешено ли пользователю выполнить действие;
- какие данные нужно получить или изменить.

После этого сервер выполняет нужную логику и формирует ответ.

Сервер может:

- получить данные из базы;
- проверить логин и пароль;
- проверить права пользователя;
- рассчитать стоимость заказа;
- создать новую запись;
- обновить существующую запись;
- удалить запись;
- обратиться к другому сервису;
- вернуть результат или ошибку.

Например, запрос:

```text
GET /recipes/1
```

может означать:

1. Найти обработчик для `GET /recipes/:id`.
2. Получить значение `id`.
3. Найти рецепт в базе данных.
4. Если рецепт найден, вернуть его со статусом `200`.
5. Если рецепт не найден, вернуть ошибку со статусом `404`.

**Frontend** не знает, как именно сервер искал рецепт. Клиенту важно только выполнить запрос по договорённым правилам и правильно обработать ответ.

### Несколько клиентов и один сервер

Один сервер может одновременно обслуживать множество клиентов.

![Схема взаимодействия клиентов и сервера через сеть](./images/client-server-network.png)

На схеме:

- слева находится сервер;
- справа находятся несколько клиентов;
- между ними находится сеть;
- каждый клиент может независимо отправить запрос;
- сервер обрабатывает запросы и возвращает каждому клиенту свой ответ.

Клиент 1 может запрашивать список рецептов:

```text
GET /recipes
```

Клиент 2 в это же время может искать пиццу:

```text
GET /recipes/search?q=pizza
```

Клиент 3 может запрашивать конкретный рецепт:

```text
GET /recipes/1
```

Это не три копии сервера. Это три независимых клиента, которые обращаются к одному API.

Сервер не должен путать ответы. Каждый HTTP-запрос является отдельным сообщением, и каждый ответ относится к конкретному запросу.

### Зачем между ними нужна сеть

Вызов обычной функции происходит внутри одной программы:

```javascript
const result = calculatePrice();
```

Программа сразу знает:

- где находится функция;
- какие аргументы она получила;
- какое значение вернула.

Обращение к серверу устроено иначе. Сервер может находиться:

- на другом компьютере;
- в другой стране;
- в облачной инфраструктуре;
- за несколькими дополнительными сервисами.

Поэтому клиент не вызывает серверную функцию напрямую. Он формирует сетевое сообщение.

```text
frontend
-> сеть
-> сервер
-> сеть
-> frontend
```

Сеть добавляет неопределённость:

- запросу требуется время;
- соединение может быть медленным;
- сервер может быть временно недоступен;
- ответ может содержать ошибку;
- пользователь может потерять интернет;
- предыдущий запрос может стать неактуальным.

Именно поэтому сетевой запрос является асинхронной операцией. JavaScript не может остановить весь интерфейс и просто ждать ответ. Браузер запускает запрос, продолжает работать, а готовый результат обрабатывает позже.

### Где находится база данных

База данных и сервер - не одно и то же. Упрощённая архитектура выглядит так:

```text
Browser
-> HTTP request
-> Server application
-> Database

Browser
<- HTTP response
<- Server application
<- Database
```

Браузер обращается к серверу. Сервер уже решает, нужно ли обращаться к базе данных.

База может хранить:

- пользователей;
- рецепты;
- товары;
- заказы;
- комментарии;
- настройки.

Сервер может вернуть не все поля из базы, а только разрешённую часть данных. Например, сервер может хранить пароль пользователя в виде защищённого значения, но никогда не должен отправлять его во frontend.

### Что такое API

`API` расшифровывается как `Application Programming Interface`. В общем смысле API - это интерфейс, через который одна программа предоставляет возможности другой программе. API существует не только в интернете. Например, браузер предоставляет JavaScript-коду DOM API:

```javascript
document.querySelector("#app");
```

Здесь `document` и `querySelector()` являются частью интерфейса браузера. В этой лекции нас интересует Web API, доступное через HTTP.

HTTP API - это договор между клиентом и сервером.

Этот договор объясняет:

- какие адреса доступны;
- какой HTTP-метод нужен;
- какие параметры можно передать;
- какие headers обязательны;
- нужен ли body;
- какой формат данных ожидает сервер;
- какой формат ответа получит клиент;
- какие статусы и ошибки возможны.

API не является самим интерфейсом страницы. API не рисует кнопки и карточки. Оно предоставляет данные и операции, которые frontend использует для построения интерфейса.

### Сервер и API - не одно и то же

Сервер - это программа, которая выполняет логику и принимает запросы. API - это доступная клиенту часть этой программы и правила взаимодействия с ней. Один сервер может предоставлять несколько API или несколько групп endpoint:

```text
/users
/recipes
/products
/orders
```

При этом внутри сервера может находиться намного больше логики, чем доступно frontend.

Можно представить это так:

```text
Server
├── внутренняя бизнес-логика
├── работа с базой данных
├── система авторизации
└── HTTP API для клиентов
```

Клиент не должен знать внутреннее устройство сервера. Он работает только с опубликованным API.

### Что такое ресурс

В REST-подобном API данные часто рассматриваются как ресурсы.

Примеры ресурсов:

- пользователь;
- рецепт;
- товар;
- заказ;
- комментарий.

Коллекция рецептов:

```text
/recipes
```

Один рецепт:

```text
/recipes/1
```

Число `1` является идентификатором ресурса.

### Что такое endpoint

**Endpoint** - это конкретная точка входа в **API**. Обычно **endpoint** определяется сочетанием:

```text
HTTP method + URL
```

Например:

```text
GET https://dummyjson.com/recipes/1
```

Здесь:

- `GET` - действие;
- `https://dummyjson.com` - адрес сервера;
- `/recipes/1` - путь к ресурсу.

Один и тот же URL может вести к разным операциям в зависимости от метода:

```text
GET    /recipes/1 -> получить рецепт
PATCH  /recipes/1 -> изменить рецепт
DELETE /recipes/1 -> удалить рецепт
```

Поэтому недостаточно смотреть только на URL. Метод является частью договора API.

### API как договор

Представим документацию одного endpoint:

```text
Method: GET
URL: /recipes/1
Body: отсутствует
Success status: 200
Success response: объект рецепта
Error status: 404
```

Клиент должен соблюдать этот договор. Если документация требует POST, а клиент отправляет GET, сервер может вернуть ошибку. Если сервер ожидает JSON, а клиент отправляет обычную строку без правильного `Content-Type`, сервер может не понять body. Если клиент обращается к несуществующему адресу, сервер может вернуть `404 Not Found`.

Именно поэтому перед использованием API разработчик читает документацию.

### Пример API рецептов

Базовый адрес DummyJSON Recipes:

```text
https://dummyjson.com/recipes
```

Примеры endpoint:

| Method     | Endpoint                    | Результат                                       |
| ---------- | --------------------------- | -------------------------------------------------------- |
| `GET`    | `/recipes`                | Получить список рецептов           |
| `GET`    | `/recipes/1`              | Получить рецепт с ID 1                    |
| `GET`    | `/recipes/search?q=pizza` | Найти рецепты                                |
| `POST`   | `/recipes/add`            | Имитировать создание рецепта   |
| `PATCH`  | `/recipes/1`              | Имитировать изменение рецепта |
| `DELETE` | `/recipes/1`              | Имитировать удаление рецепта   |

Полный URL получается из базового адреса и endpoint:

```text
https://dummyjson.com + /recipes/1
```

Результат:

```text
https://dummyjson.com/recipes/1
```

### Как frontend использует API

Рассмотрим поиск рецептов. Пользователь вводит:

```text
pizza
```

Frontend:

1. Получает строку из input.
2. Создаёт query params.
3. Вызывает `fetch()`.
4. Ожидает Response.
5. Проверяет status.
6. Читает JSON.
7. Получает массив рецептов.
8. Создаёт карточки.

Сервер:

1. Получает GET-запрос.
2. Читает параметр `q`.
3. Ищет подходящие рецепты.
4. Формирует JSON.
5. Возвращает HTTP-ответ.

```text
User
-> input "pizza"
-> frontend
-> GET /recipes/search?q=pizza
-> server
-> JSON response
-> frontend
-> recipe cards
```

Frontend и сервер решают разные задачи, но работают как части одного приложения.

### Ответственность frontend и сервера

Frontend отвечает за:

- удобный интерфейс;
- базовую проверку формы;
- отправку запроса;
- показ loading;
- отображение результата;
- понятное сообщение об ошибке.

Сервер отвечает за:

- окончательную проверку данных;
- права доступа;
- безопасность;
- работу с базой;
- изменение данных;
- формирование корректного ответа.

Проверка во frontend нужна для удобства, но ей нельзя доверять как единственной защите. Пользователь может изменить JavaScript или отправить запрос без интерфейса. Поэтому сервер всегда должен проверять данные самостоятельно.

### Публичное и закрытое API

Публичное API можно использовать по опубликованным правилам. Некоторые публичные API работают без ключа. Другие требуют API key или access token. Закрытое API предназначено только для конкретного приложения или внутренних сервисов.

Важно понимать:

> Доступность адреса в интернете не означает, что его можно использовать без правил и ограничений.

Перед использованием API нужно проверить:

- документацию;
- необходимость ключа;
- ограничения количества запросов;
- условия использования;
- поддержку CORS;
- разрешённые методы.

### Учебный API в этой лекции

В лекции используется DummyJSON Recipes:

```text
https://dummyjson.com/recipes
```

Он подходит для обучения, потому что:

- не требует секретного ключа;
- возвращает JSON;
- содержит изображения;
- поддерживает список и получение по ID;
- поддерживает поиск;
- поддерживает query params;
- имитирует POST, PATCH и DELETE.

Изменяющие запросы в DummyJSON не сохраняют данные навсегда. Сервер возвращает учебный ответ, чтобы frontend мог потренироваться обрабатывать результат.

Теперь, когда роли клиента, сервера и API понятны, можно подробно разобрать язык их общения - HTTP.

## HTTP и HTTPS

`HTTP` - это протокол обмена сообщениями между клиентом и сервером. Протокол определяет структуру запроса и ответа.

`HTTPS` использует тот же HTTP, но передаёт данные через защищённое соединение.

```text
HTTP  -> данные передаются без шифрования соединения
HTTPS -> соединение между клиентом и сервером зашифровано
```

Для реальных сайтов и API нужно использовать HTTPS.

## Из чего состоит URL

Рассмотрим адрес:

```text
https://dummyjson.com/recipes/search?q=pizza&limit=6
```

Его можно разделить на части:

```text
https                     protocol
dummyjson.com             host
/recipes/search           path
?q=pizza&limit=6          query string
```

### Protocol

Определяет способ взаимодействия:

```text
https
```

### Host

Указывает сервер:

```text
dummyjson.com
```

### Path

Указывает конкретный ресурс:

```text
/recipes/search
```

### Query params

Передают дополнительные параметры:

```text
q=pizza
limit=6
```

Знак `?` начинает query string, а `&` разделяет параметры.

## Структура HTTP-запроса

У HTTP-запроса есть четыре основные части:

1. URL.
2. Method.
3. Headers.
4. Body.

Упрощённый запрос создания рецепта может выглядеть так:

```http
POST /recipes/add HTTP/1.1
Host: dummyjson.com
Accept: application/json
Content-Type: application/json

{"name":"Student Pizza","cuisine":"Italian"}
```

Браузер формирует настоящее HTTP-сообщение самостоятельно. В JavaScript мы задаём только необходимые параметры через `fetch()`.

## HTTP-методы

Метод сообщает серверу, какое действие хочет выполнить клиент.

| Метод | Назначение                                                   | Обычно имеет body |
| ---------- | ---------------------------------------------------------------------- | ---------------------------- |
| `GET`    | Получить данные                                          | Нет                       |
| `POST`   | Создать запись или отправить действие | Да                         |
| `PUT`    | Полностью заменить ресурс                       | Да                         |
| `PATCH`  | Изменить часть ресурса                             | Да                         |
| `DELETE` | Удалить ресурс                                            | Обычно нет          |

### GET

Получить список:

```text
GET /recipes
```

Получить один рецепт:

```text
GET /recipes/1
```

GET не должен изменять данные на сервере.

### POST

Создать новую запись:

```text
POST /recipes/add
```

Данные новой записи передаются в body.

### PUT и PATCH

`PUT` обычно описывает полную замену ресурса.

`PATCH` изменяет только переданные поля.

Например, нужно изменить только название:

```javascript
{
  name: "Updated Pizza"
}
```

Для такого действия подходит PATCH.

### DELETE

Удалить ресурс:

```text
DELETE /recipes/1
```

У DELETE часто нет body. ID удаляемого ресурса уже находится в URL.

## Headers

Headers - это служебная информация о запросе или ответе. Header состоит из имени и значения:

```text
Content-Type: application/json
```

Headers не являются основными данными приложения. Они объясняют, как серверу и браузеру нужно обработать сообщение.

### Request headers

Request headers отправляются клиентом.

| Header              | Назначение                                                          |
| ------------------- | ----------------------------------------------------------------------------- |
| `Accept`          | Какой формат ответа клиент хочет получить |
| `Content-Type`    | В каком формате отправлено тело запроса     |
| `Authorization`   | Данные авторизации                                           |
| `Accept-Language` | Предпочитаемый язык ответа                            |

Пример:

```javascript
const headers = {
  "Accept": "application/json",
  "Content-Type": "application/json",
};
```

### Response headers

Response headers отправляются сервером.

Они могут сообщать:

- формат ответа;
- правила кеширования;
- размер содержимого;
- настройки CORS;
- информацию о сервере.

Прочитать header ответа можно через `response.headers`:

```javascript
const contentType = response.headers.get(
  "content-type"
);

console.log(contentType);
```

### `Accept` и `Content-Type`

Эти headers часто путают.

```text
Accept       -> какой ответ хочет получить клиент
Content-Type -> в каком формате отправлено текущее body
```

Пример:

```javascript
const headers = {
  "Accept": "application/json",
  "Content-Type": "application/json",
};
```

Первый header говорит:

> Верните ответ в формате JSON.

Второй говорит:

> Тело моего запроса содержит JSON.

Для обычного GET без body указывать `Content-Type` обычно не нужно.

### Какие headers задаёт браузер

Некоторые headers браузер создаёт самостоятельно:

- `Host`;
- `Origin`;
- `Content-Length`;
- часть headers соединения;
- часть headers безопасности.

Не нужно пытаться вручную управлять каждым HTTP-header.

### Authorization и секретные ключи

Некоторые API требуют:

```text
Authorization: Bearer token
```

Любое значение, добавленное во frontend-код, можно увидеть в DevTools.

Поэтому:

- пользовательский access token может использоваться во frontend по правилам конкретной системы авторизации;
- приватный API key нельзя хранить во frontend;
- секретные ключи должны находиться на сервере или в serverless function.

## Body

Body содержит данные, которые клиент отправляет серверу. JavaScript-объект нельзя отправить как JSON без преобразования:

```javascript
const recipe = {
  name: "Student Pizza",
  cuisine: "Italian",
};
```

Для отправки объект превращают в JSON-строку:

```javascript
const body = JSON.stringify(recipe);
```

В `fetch()` это выглядит так:

```javascript
fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify(recipe),
});
```

`fetch()` не позволяет передавать body для GET и HEAD. Данные для такого запроса передают через URL и query params.

## Структура HTTP-ответа

У ответа есть:

1. Status code.
2. Headers.
3. Body.

Упрощённый ответ:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":1,"name":"Classic Margherita Pizza"}
```

### Status code

Status code показывает результат обработки запроса.

Группы статусов:

| Группа | Значение                           |
| ------------ | ------------------------------------------ |
| `1xx`      | Информационный ответ    |
| `2xx`      | Успех                                 |
| `3xx`      | Перенаправление             |
| `4xx`      | Ошибка запроса клиента |
| `5xx`      | Ошибка сервера                |

Основные статусы:

| Статус                  | Значение                        |
| ----------------------------- | --------------------------------------- |
| `200 OK`                    | Запрос выполнен           |
| `201 Created`               | Ресурс создан               |
| `204 No Content`            | Успех без body                  |
| `400 Bad Request`           | Некорректный запрос   |
| `401 Unauthorized`          | Нужна аутентификация |
| `403 Forbidden`             | Доступ запрещён           |
| `404 Not Found`             | Ресурс не найден          |
| `500 Internal Server Error` | Ошибка сервера             |

Важно:

> HTTP-ошибка означает, что сервер ответил. Ответ просто имеет статус ошибки.

## Просмотр запроса в DevTools

Откройте вкладку Network:

1. Откройте DevTools.
2. Перейдите во вкладку Network.
3. Выполните запрос.
4. Выберите запрос в списке.

Основные вкладки:

- Headers - URL, method, status, request headers и response headers;
- Payload - body отправленного запроса;
- Preview - удобное представление ответа;
- Response - исходное тело ответа;
- Timing - время выполнения этапов запроса.

DevTools позволяет увидеть настоящий HTTP-обмен, а не только итоговый JavaScript-объект.

## `fetch()`

![](./images/node-js-fetch-thumbnail.webp)

`fetch()` - встроенная браузерная функция для отправки HTTP-запросов.

Сигнатура:

```javascript
fetch(url, options)
```

Первый аргумент:

```javascript
url
```

Второй аргумент необязательный:

```javascript
options
```

В options можно передать:

- `method`;
- `headers`;
- `body`;
- `signal`;
- другие настройки запроса.

`fetch()` всегда возвращает Promise:

```javascript
const responsePromise = fetch(
  "https://dummyjson.com/recipes/1"
);

console.log(responsePromise);
```

Promise завершится объектом `Response`.

## Первый GET через `then()`

Сначала свяжем `fetch()` с предыдущей лекцией:

```javascript
fetch("https://dummyjson.com/recipes/1")
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error.message);
  });
```

На этом этапе в `response` ещё нет готового объекта рецепта. Это объект HTTP-ответа.

Дальше в лекции будем использовать `async/await`.

## Первый GET через `async/await`

```javascript
async function loadRecipe() {
  const response = await fetch(
    "https://dummyjson.com/recipes/1"
  );

  console.log(response);
}

loadRecipe();
```

Последовательность:

```text
fetch(url)
-> Promise
-> await
-> Response
```

## Объект `Response`

`Response` представляет HTTP-ответ.

Основные свойства:

| Свойство | Что содержит                            |
| ---------------- | -------------------------------------------------- |
| `status`       | Числовой HTTP-статус                 |
| `statusText`   | Текст статуса                          |
| `ok`           | `true` для статусов от 200 до 299 |
| `url`          | Итоговый URL                               |
| `headers`      | Headers ответа                               |
| `bodyUsed`     | Было ли тело уже прочитано   |

Пример:

```javascript
async function inspectResponse() {
  const response = await fetch(
    "https://dummyjson.com/recipes/1"
  );

  console.log("status:", response.status);
  console.log("ok:", response.ok);
  console.log("url:", response.url);
  console.log(
    "content-type:",
    response.headers.get("content-type")
  );
}

inspectResponse();
```

### Методы чтения body

У Response есть методы:

| Метод                 | Результат                        |
| -------------------------- | ----------------------------------------- |
| `response.json()`        | JavaScript-данные из JSON         |
| `response.text()`        | Строка                              |
| `response.blob()`        | Blob для бинарных данных |
| `response.arrayBuffer()` | Массив байтов                 |
| `response.formData()`    | Данные формы                   |

Для API чаще всего используется `response.json()`.

## Почему `response.json()` возвращает Promise

Promise от `fetch()` завершается, когда браузер получил status и headers ответа. Тело ответа в этот момент ещё может продолжать загружаться.

`response.json()` должен:

1. Дочитать body.
2. Получить текст.
3. Преобразовать JSON-текст в JavaScript-данные.

Поэтому метод возвращает Promise:

```javascript
const dataPromise = response.json();

console.log(dataPromise);
```

Обычно результат получают через `await`:

```javascript
const recipe = await response.json();
```

Body ответа обычно читают один раз. После чтения `response.bodyUsed` становится `true`.

## JSON

`JSON` - текстовый формат обмена данными.

### JavaScript-объект

```javascript
const user = {
  name: "Alex",
  age: 27,
};
```

### JSON-строка

```javascript
const jsonString =
  '{"name":"Alex","age":27}';
```

Объект и JSON-строка не являются одним и тем же значением.

```text
JavaScript object -> значение в программе
JSON string       -> текст для передачи или хранения
```

### `JSON.stringify()`

Преобразует JavaScript-значение в JSON-строку:

```javascript
const recipe = {
  name: "Student Pizza",
  cuisine: "Italian",
};

const json = JSON.stringify(recipe);

console.log(json);
```

### `JSON.parse()`

Преобразует JSON-строку в JavaScript-значение:

```javascript
const json =
  '{"name":"Student Pizza","cuisine":"Italian"}';

const recipe = JSON.parse(json);

console.log(recipe.name);
```

JSON не поддерживает функции, комментарии и значение `undefined` как обычные поля объекта.

При работе с `fetch()` обычно не нужно вручную вызывать `JSON.parse()`, потому что это делает `response.json()`.

## Полный GET одного рецепта

Теперь объединим основные шаги:

```javascript
async function getRecipe(id) {
  const response = await fetch(
    `https://dummyjson.com/recipes/${id}`
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  const recipe = await response.json();

  return recipe;
}

async function run() {
  try {
    const recipe = await getRecipe(1);

    console.log(recipe.name);
    console.log(recipe.cuisine);
    console.log(recipe.rating);
  } catch (error) {
    console.log(error.message);
  }
}

run();
```

Последовательность:

```text
getRecipe(1)
-> fetch()
-> Response
-> response.ok
-> response.json()
-> recipe
```

## Почему `fetch()` не падает на 404

Проверим отсутствующий рецепт:

```javascript
fetch(
  "https://dummyjson.com/recipes/999999"
)
  .then(function (response) {
    console.log(response.status);
  })
  .catch(function (error) {
    console.log("Network error");
  });
```

Сервер отвечает статусом `404`.

Но Promise от `fetch()` переходит в `fulfilled`, потому что:

- запрос дошёл до сервера;
- сервер сформировал ответ;
- браузер получил Response.

Поэтому HTTP-статус нужно проверять вручную:

```javascript
if (!response.ok) {
  throw new Error(
    `HTTP error: ${response.status}`
  );
}
```

## Виды ошибок

Полезно различать четыре ситуации.

### HTTP-ошибка

Сервер ответил статусом ошибки:

```text
404
500
```

`fetch()` возвращает Response. Мы сами проверяем `response.ok`.

### Сетевая ошибка

Браузер не смог получить ответ:

- нет соединения;
- неверный домен;
- соединение прервано.

Promise от `fetch()` переходит в `rejected`.

### CORS-ошибка

Сервер не разрешил браузеру передать ответ JavaScript-коду другого origin. Для JavaScript такая ситуация обычно выглядит как отклонённый Promise и попадает в `catch`.

### Ошибка обработки данных

Сервер ответил, но body не удалось обработать ожидаемым способом. Например, код ожидает JSON, а сервер вернул HTML.

## CORS на базовом уровне

Origin состоит из:

```text
protocol + host + port
```

Например, эти origin отличаются:

```text
http://localhost:5500
https://dummyjson.com
```

Браузер применяет Same-Origin Policy. JavaScript не может свободно читать ответы любого сайта. Сервер должен разрешить доступ с помощью CORS headers.

Один из них:

```text
Access-Control-Allow-Origin
```

Если сервер не разрешает доступ, frontend не может исправить это обычной настройкой `fetch()`.

Не используйте:

```javascript
fetch(url, {
  mode: "no-cors",
});
```

как способ получить данные API.

В режиме `no-cors` ответ становится opaque:

- body нельзя прочитать;
- status недоступен как обычный HTTP-статус;
- headers почти недоступны.

Решение должно находиться на сервере, в настройке API или в собственном backend-прокси.

DummyJSON разрешает запросы из браузера, поэтому подходит для учебной практики.

## GET списка рецептов

Endpoint:

```text
GET https://dummyjson.com/recipes?limit=6
```

Код:

```javascript
async function getRecipes() {
  const response = await fetch(
    "https://dummyjson.com/recipes?limit=6"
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

Важно посмотреть на структуру ответа:

```javascript
const data = {
  recipes: [],
  total: 50,
  skip: 0,
  limit: 6
};
```

API возвращает объект, а массив рецептов находится в свойстве `recipes`.

Использование:

```javascript
async function showRecipes() {
  try {
    const recipes = await getRecipes();

    console.log(recipes);
  } catch (error) {
    console.log(error.message);
  }
}

showRecipes();
```

## Query params и `URLSearchParams`

Query params передают дополнительные параметры в URL.

Пример:

```text
/recipes/search?q=pizza&limit=6
```

Собирать строку вручную неудобно:

```javascript
const url =
  "/recipes/search?q=" + query + "&limit=6";
```

Проблемы:

- специальные символы нужно кодировать;
- легко забыть `?` или `&`;
- строку сложно расширять.

Используйте `URLSearchParams`:

```javascript
const params = new URLSearchParams({
  q: "pizza",
  limit: "6",
});

console.log(params.toString());
```

Результат:

```text
q=pizza&limit=6
```

Функция поиска:

```javascript
async function searchRecipes(query) {
  const params = new URLSearchParams({
    q: query,
    limit: "6",
  });

  const response = await fetch(
    `https://dummyjson.com/recipes/search?${params}`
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

`URLSearchParams` самостоятельно кодирует пробелы и специальные символы.

## POST: отправка JSON

Создадим учебный рецепт:

```javascript
const newRecipe = {
  name: "Student Pizza",
  cuisine: "Italian",
  difficulty: "Easy",
};
```

Запрос:

```javascript
async function createRecipe(recipe) {
  const response = await fetch(
    "https://dummyjson.com/recipes/add",
    {
      method: "POST",
      headers: {
        "Accept": "application/json",
        "Content-Type": "application/json",
      },
      body: JSON.stringify(recipe),
    }
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}
```

Использование:

```javascript
async function runCreate() {
  try {
    const createdRecipe = await createRecipe(
      newRecipe
    );

    console.log(createdRecipe);
  } catch (error) {
    console.log(error.message);
  }
}

runCreate();
```

Разберите запрос:

```text
URL          -> /recipes/add
method       -> POST
Accept       -> ожидаем JSON
Content-Type -> отправляем JSON
body         -> JSON.stringify(recipe)
```

## PATCH: частичное обновление

Изменим только название рецепта:

```javascript
const changes = {
  name: "Updated Student Pizza",
};
```

Запрос:

```javascript
async function updateRecipe(id, changes) {
  const response = await fetch(
    `https://dummyjson.com/recipes/${id}`,
    {
      method: "PATCH",
      headers: {
        "Accept": "application/json",
        "Content-Type": "application/json",
      },
      body: JSON.stringify(changes),
    }
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}
```

Использование:

```javascript
updateRecipe(1, changes)
  .then(function (recipe) {
    console.log(recipe);
  })
  .catch(function (error) {
    console.log(error.message);
  });
```

PATCH отправляет только изменяемые поля.

## DELETE: удаление

```javascript
async function deleteRecipe(id) {
  const response = await fetch(
    `https://dummyjson.com/recipes/${id}`,
    {
      method: "DELETE",
      headers: {
        "Accept": "application/json",
      },
    }
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}
```

Использование:

```javascript
async function runDelete() {
  try {
    const deletedRecipe = await deleteRecipe(1);

    console.log(deletedRecipe.isDeleted);
    console.log(deletedRecipe.deletedOn);
  } catch (error) {
    console.log(error.message);
  }
}

runDelete();
```

У DELETE нет body, потому что ID находится в URL.

## Ограничение учебного API

DummyJSON имитирует POST, PATCH и DELETE.

Сервер возвращает правдоподобный ответ:

- POST возвращает объект с новым ID;
- PATCH возвращает объект с изменениями;
- DELETE возвращает данные об удалении.

Но изменения не сохраняются в общей базе навсегда. После перезагрузки исходные данные останутся прежними. Это нормальное поведение mock API. Его задача - дать frontend-разработчику возможность потренировать запросы.

## Отмена запроса через `AbortController`

Иногда предыдущий запрос больше не нужен. Например, пользователь быстро вводит:

```text
p
pi
piz
pizza
```

Если отправлять запрос после каждого изменения, старый ответ может прийти позже нового.

Создаём controller:

```javascript
const controller = new AbortController();
```

Передаём его signal в `fetch()`:

```javascript
fetch(url, {
  signal: controller.signal,
});
```

Отменяем запрос:

```javascript
controller.abort();
```

Пример поиска:

```javascript
let searchController = null;

async function searchRecipesWithAbort(query) {
  if (searchController !== null) {
    searchController.abort();
  }

  searchController = new AbortController();

  const params = new URLSearchParams({
    q: query,
    limit: "6",
    delay: "1000",
  });

  try {
    const response = await fetch(
      `https://dummyjson.com/recipes/search?${params}`,
      {
        signal: searchController.signal,
      }
    );

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    const data = await response.json();

    return data.recipes;
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Previous request aborted");
      return null;
    }

    throw error;
  }
}
```

Отмена не является обычной ошибкой интерфейса. Пользователю не нужно показывать сообщение `Loading failed`, если приложение само отменило устаревший поиск.

В примере отменённый поиск возвращает `null`. Вызывающий код должен проверить это значение и не обновлять интерфейс результатом устаревшего запроса.

Для первой практики AbortController можно считать дополнительной задачей.

## Безопасный рендер данных API

Данные API являются внешними данными. Не вставляйте строки API напрямую через `innerHTML`.

Создадим карточку:

```javascript
function createRecipeCard(recipe) {
  const article = document.createElement("article");
  const image = document.createElement("img");
  const title = document.createElement("h3");
  const cuisine = document.createElement("p");
  const rating = document.createElement("p");

  image.src = recipe.image;
  image.alt = recipe.name;

  title.textContent = recipe.name;
  cuisine.textContent = `Cuisine: ${recipe.cuisine}`;
  rating.textContent = `Rating: ${recipe.rating}`;

  article.append(
    image,
    title,
    cuisine,
    rating
  );

  return article;
}
```

Рендер списка:

```javascript
function renderRecipes(recipes, container) {
  const cards = recipes.map(function (recipe) {
    return createRecipeCard(recipe);
  });

  container.replaceChildren(...cards);
}
```

`textContent` не интерпретирует строку как HTML.

## Состояния простого интерфейса

Для сетевого интерфейса достаточно явно показать:

```text
loading -> запрос выполняется
success -> данные отображены
empty   -> запрос успешен, но массив пустой
error   -> запрос завершился ошибкой
```

Пример:

```javascript
async function loadAndRenderRecipes() {
  loadButton.disabled = true;
  statusElement.textContent = "Loading...";
  recipesElement.replaceChildren();

  try {
    const recipes = await getRecipes();

    if (recipes.length === 0) {
      statusElement.textContent = "Nothing found";
      return;
    }

    renderRecipes(recipes, recipesElement);
    statusElement.textContent = "";
  } catch (error) {
    statusElement.textContent =
      `Error: ${error.message}`;
  } finally {
    loadButton.disabled = false;
  }
}
```

Состояния здесь не являются отдельной сложной системой. Это понятная обратная связь для пользователя.

## Частые ошибки новичков

### 1. Ожидать данные прямо из `fetch()`

Неправильно:

```javascript
const recipe = fetch(url);
```

В переменной находится Promise.

### 2. Считать Response готовыми данными

Неправильно:

```javascript
const response = await fetch(url);

console.log(response.name);
```

Нужно прочитать body:

```javascript
const recipe = await response.json();
```

### 3. Не проверять `response.ok`

`fetch()` не создаёт ошибку только из-за статуса 404 или 500.

### 4. Забывать второй `await`

Неправильно:

```javascript
const recipe = response.json();

console.log(recipe.name);
```

`response.json()` тоже возвращает Promise.

### 5. Отправлять объект без `JSON.stringify()`

Неправильно:

```javascript
body: recipe
```

Правильно:

```javascript
body: JSON.stringify(recipe)
```

### 6. Добавлять `Content-Type` без body

Для обычного GET этот header не нужен.

### 7. Использовать `mode: "no-cors"` как исправление

Opaque response нельзя нормально прочитать.

### 8. Смешивать сеть и рендер в одной большой функции

Полезно разделять:

- получение данных;
- создание элементов;
- обработчик события.

## Заключение

В этой лекции вы перешли от искусственного `fakeRequest()` к настоящему HTTP.

Основная последовательность:

```text
fetch(url, options)
-> Promise
-> Response
-> response.ok
-> response.json()
-> JavaScript data
-> render
```

Для отправки данных:

```text
JavaScript object
-> JSON.stringify()
-> body
-> HTTP request
```

Самое важное:

- метод описывает действие;
- URL указывает ресурс;
- headers описывают сообщение;
- body содержит отправляемые данные;
- status описывает результат;
- `fetch()` возвращает Promise;
- Response ещё не является готовыми данными;
- HTTP-статусы нужно проверять вручную;
- данные API нужно безопасно отображать.

В следующей лекции мы разделим сетевую логику, рендер и обработчики событий по отдельным модулям.

## Чек-лист после лекции

После лекции вы должны уметь:

- объяснить роли клиента и сервера;
- прочитать URL и найти query params;
- назвать основные части HTTP-запроса;
- выбрать GET, POST, PATCH или DELETE;
- объяснить различие `Accept` и `Content-Type`;
- отправить body через `JSON.stringify()`;
- прочитать status и headers ответа;
- проверить `response.ok`;
- получить данные через `response.json()`;
- обработать HTTP-ошибку через `throw`;
- собрать параметры через `URLSearchParams`;
- объяснить CORS на базовом уровне;
- отрисовать данные через `createElement()` и `textContent`.

## Практика

Практика состоит из двух частей:

1. Сетевая лаборатория в DevTools.
2. Небольшой Recipe Explorer.

## Часть 1. Сетевая лаборатория

### Задача 1. GET и Response

Откройте Console в DevTools и отправьте запрос:

```javascript
const response = await fetch(
  "https://dummyjson.com/recipes/1"
);

console.log(response);
```

В DevTools найдите:

- Request URL;
- Request Method;
- Status Code;
- Response Headers;
- Response body.

Затем получите JSON и выведите название рецепта.

### Задача 2. HTTP-ошибка

Запросите:

```text
https://dummyjson.com/recipes/999999
```

Добавьте проверку `response.ok`. При статусе 404 создайте ошибку:

```javascript
throw new Error(
  `HTTP error: ${response.status}`
);
```

Обработайте её через `try/catch`.

### Задача 3. POST

Создайте объект:

```javascript
const recipeDraft = {
  name: "Frontend Pizza",
  cuisine: "Italian",
  difficulty: "Easy",
};
```

Отправьте его на:

```text
POST https://dummyjson.com/recipes/add
```

Обязательно добавьте:

```javascript
const headers = {
  "Accept": "application/json",
  "Content-Type": "application/json",
};
```

В DevTools откройте Payload и убедитесь, что объект отправлен как JSON.

Выведите полученный ID.

### Задача 4. PATCH и DELETE

Сначала измените название рецепта с ID `1` через PATCH:

```javascript
{
  name: "Updated Frontend Pizza"
}
```

Затем отправьте DELETE для рецепта с ID `1`.

Для обоих запросов:

- проверьте `response.ok`;
- получите JSON;
- выведите ответ;
- найдите method и status во вкладке Network.

## Часть 2. Recipe Explorer

### Начальная разметка

```html
<form id="search-form">
  <label for="search-input">Search recipes</label>
  <input
    id="search-input"
    name="query"
    type="search"
    placeholder="pizza"
  >
  <button id="search-button" type="submit">
    Search
  </button>
</form>

<p id="recipes-status">Ready</p>
<div id="recipes-list"></div>
```

### Задача 5. Найти элементы

Получите:

- `#search-form`;
- `#search-input`;
- `#search-button`;
- `#recipes-status`;
- `#recipes-list`.

### Задача 6. Создать функцию запроса

Создайте:

```javascript
async function getRecipes(query) {

}
```

Функция должна:

1. Создать `URLSearchParams`.
2. Передать `q`, `limit` и `delay`.
3. Выполнить GET к `/recipes/search`.
4. Проверить `response.ok`.
5. Получить JSON.
6. Вернуть `data.recipes`.

Используйте:

```javascript
const params = new URLSearchParams({
  q: query,
  limit: "6",
  delay: "1000",
});
```

### Задача 7. Создать карточку

Создайте функцию:

```javascript
function createRecipeCard(recipe) {

}
```

Карточка должна содержать:

- изображение;
- название;
- кухню;
- сложность;
- рейтинг.

Используйте `createElement()` и `textContent`.

### Задача 8. Создать рендер списка

Создайте:

```javascript
function renderRecipes(recipes) {

}
```

Функция должна:

1. Создать карточку для каждого рецепта.
2. Заменить содержимое `#recipes-list` через `replaceChildren()`.

### Задача 9. Выполнить поиск

Добавьте обработчик `submit`.

Перед запросом:

- вызовите `event.preventDefault()`;
- заблокируйте кнопку;
- покажите `Loading...`;
- очистите предыдущий список.

Внутри `try`:

- получите значение input;
- вызовите `getRecipes(query)`;
- проверьте пустой массив;
- отрисуйте карточки.

В `catch` покажите:

```text
Error: сообщение
```

В `finally` разблокируйте кнопку.

### Задача 10. Проверить сценарии

Проверьте:

1. Поиск `pizza`.
2. Поиск `chicken`.
3. Запрос, который возвращает пустой массив.
4. Ошибочный URL.
5. Несколько последовательных поисков.

### Дополнительная задача

Добавьте `AbortController`.

При новом поиске предыдущий незавершённый запрос должен отменяться.

Не показывайте пользователю ошибку для `AbortError`.

## Домашняя работа

Создайте страницу `Product Catalog`, которая загружает товары из DummyJSON и отображает их в виде карточек.

Основная цель работы:

```text
fetch
-> Response
-> JSON
-> массив products
-> карточки товаров
```

В этой домашней работе нет готового дизайна карточки. Вы самостоятельно решаете, как она будет выглядеть.

### Минимальная начальная разметка

```html
<button id="load-products" type="button">
  Load products
</button>

<p id="products-status">Ready</p>

<div id="products-list"></div>
```

Можно добавить:

- заголовок страницы;
- описание;
- дополнительную обёртку;
- собственные классы;
- декоративные элементы.

ID кнопки, статуса и контейнера можно оставить как в примере, чтобы было проще писать JavaScript.

### API

Используйте endpoint:

```text
https://dummyjson.com/products?limit=8&delay=1000
```

Параметр `limit=8` ограничивает количество товаров.

Параметр `delay=1000` добавляет учебную задержку, чтобы состояние `Loading...` было заметно.

Ответ имеет структуру:

```javascript
const data = {
  products: [],
  total: 194,
  skip: 0,
  limit: 8,
};
```

Массив товаров находится в:

```javascript
data.products
```

### Обязательные данные карточки

Каждая карточка должна показывать:

- изображение `thumbnail`;
- название `title`;
- категорию `category`;
- цену `price`;
- рейтинг `rating`.

Можно дополнительно использовать:

- `description`;
- `discountPercentage`;
- `stock`;
- `brand`;
- другие доступные поля.

Дополнительные поля не являются обязательными.

### Свобода дизайна

Готовой HTML-структуры карточки нет.

Вы самостоятельно выбираете:

- корневой HTML-элемент;
- порядок данных;
- расположение изображения;
- вертикальную или горизонтальную композицию;
- цвета;
- отступы;
- шрифты;
- границы и тени;
- внешний вид цены;
- способ отображения рейтинга;
- наличие badge;
- hover-эффекты;
- количество колонок;
- адаптивное поведение.

Возможные направления:

```text
вертикальная карточка интернет-магазина
горизонтальная карточка с большим описанием
компактная карточка каталога
карточка с изображением на фоне
карточка с акцентом на цену и скидку
минималистичная карточка без декоративных элементов
```

### Технические требования к карточке

Карточка создаётся функцией:

```javascript
function createProductCard(product) {

}
```

Используйте:

- `document.createElement()`;
- `textContent`;
- свойство `src`;
- свойство `alt`;
- `append()` или `appendChild()`.

Не вставляйте данные API через `innerHTML`. Функция должна вернуть готовый DOM-элемент:

```javascript
return card;
```

Название переменной `card` является примером. Можно выбрать другое понятное название.

### Задача 1. Подготовить страницу

Создайте HTML-файл, подключите JavaScript и добавьте минимальную разметку. Добавьте собственные CSS-стили страницы и контейнера карточек. Для расположения карточек можно использовать Grid или Flexbox.

### Задача 2. Найти DOM-элементы

Получите:

- кнопку `#load-products`;
- статус `#products-status`;
- контейнер `#products-list`.

Сохраните их в отдельные переменные.

### Задача 3. Создать функцию получения товаров

Создайте:

```javascript
async function getProducts() {

}
```

Функция должна:

1. Выполнить `fetch()`.
2. Проверить `response.ok`.
3. При ошибочном статусе выполнить `throw`.
4. Получить JSON через `response.json()`.
5. Вернуть `data.products`.

Функция `getProducts()` не должна работать с DOM. Её задача - только получить и вернуть данные.

### Задача 4. Исследовать товар

До создания карточки выведите один товар в консоль:

```javascript
console.log(products[0]);
```

Посмотрите:

- какие поля находятся в объекте;
- какие значения являются строками;
- где находится изображение;
- какие дополнительные данные можно использовать в дизайне.

Не начинайте создавать карточку, пока не изучите структуру объекта.

### Задача 5. Создать собственную карточку

Реализуйте:

```javascript
function createProductCard(product) {

}
```

Карточка должна содержать все обязательные данные, но её структура и дизайн остаются на ваше усмотрение.

Обязательно добавьте изображению:

```javascript
image.src = product.thumbnail;
image.alt = product.title;
```

Текстовые данные добавляйте через `textContent`.

### Задача 6. Отрисовать каталог

Создайте:

```javascript
function renderProducts(products) {

}
```

Функция должна:

1. Получить массив товаров.
2. Создать карточку для каждого товара.
3. Заменить содержимое контейнера.

Можно использовать:

```javascript
products.map(function (product) {
  return createProductCard(product);
});
```

Для вставки используйте `replaceChildren()`.

### Задача 7. Запустить загрузку

Добавьте обработчик `click` для кнопки `Load products`. Основную асинхронную логику можно поместить в функцию:

```javascript
async function loadProducts() {

}
```

Внутри неё вызовите `getProducts()` и передайте полученный массив в `renderProducts()`.

### Задача 8. Показать loading

До начала запроса:

- заблокируйте кнопку;
- установите статус `Loading...`;
- очистите предыдущие карточки.

Пользователь должен понимать, что запрос выполняется.

### Задача 9. Обработать результат и ошибку

Используйте `try/catch/finally`.

Если массив содержит товары:

- отрисуйте карточки;
- очистите статус или покажите `Products loaded`.

Если массив пустой:

```text
No products found
```

Если произошла ошибка:

```text
Error: сообщение
```

В `finally` снова разблокируйте кнопку.

### Задача 10. Проверить работу

Проверьте:

1. До клика отображается `Ready`.
2. После клика появляется `Loading...`.
3. Кнопка блокируется.
4. Через секунду появляются восемь карточек.
5. Все изображения имеют `alt`.
6. Все обязательные данные отображаются.
7. Карточки имеют единый стиль.
8. После завершения кнопка снова активна.
9. При ошибочном URL показывается понятная ошибка.
10. Повторный клик снова загружает каталог без дублирования карточек.

### Дополнительное задание

Добавьте поиск товаров. Используйте endpoint:

```text
https://dummyjson.com/products/search
```

Соберите query params через `URLSearchParams`:

```text
q
limit=8
delay=1000
```

После нового поиска старые карточки должны заменяться, а не добавляться в конец.

## Интересные бесплатные API для практики

После знакомства с `fetch()` полезно собрать несколько небольших проектов на разных данных. Это помогает увидеть, что общий принцип запроса не меняется:

```text
URL
-> fetch()
-> Response
-> response.json()
-> данные конкретного API
```

Меняется только структура ответа и правила конкретного сервиса.

Важно понимать: слово "бесплатный" не всегда означает "без ограничений". У API могут быть:

- ограничения количества запросов;
- правила допустимого использования;
- обязательная ссылка на источник;
- бесплатный доступ только для обучения;
- отдельные условия для коммерческого проекта;
- необходимость зарегистрировать API key.

Перед началом проекта всегда проверяйте актуальную документацию.

### DummyJSON

Документация: [DummyJSON Docs](https://dummyjson.com/docs)

Ключ не требуется.

Доступны:

- товары;
- рецепты;
- пользователи;
- корзины;
- посты;
- комментарии;
- задачи.

Пример:

```text
https://dummyjson.com/products?limit=8
```

Подходит для:

- каталога товаров;
- поиска рецептов;
- списка пользователей;
- корзины;
- тренировки GET, POST, PATCH и DELETE.

POST, PATCH и DELETE имитируются, но не сохраняют изменения навсегда.

### JSONPlaceholder

Документация: [JSONPlaceholder Guide](https://jsonplaceholder.typicode.com/guide/)

Ключ не требуется.

Доступны учебные:

- posts;
- comments;
- albums;
- photos;
- todos;
- users.

Пример:

```text
https://jsonplaceholder.typicode.com/posts?_limit=5
```

Подходит для первого знакомства с HTTP и простого CRUD. Данные не содержат красивых изображений товаров или рецептов, поэтому этот API удобнее для консольных примеров и небольших списков.

Изменяющие запросы также не сохраняются навсегда.

### PokéAPI

Документация: [PokéAPI](https://pokeapi.co/docs/v2)

Авторизация не требуется. API предоставляет данные только через GET.

Пример:

```text
https://pokeapi.co/api/v2/pokemon/pikachu
```

Можно получить:

- имя покемона;
- изображения;
- характеристики;
- способности;
- типы;
- игровые данные.

Идеи проектов:

- поиск покемона по имени;
- Pokédex;
- карточка персонажа;
- сравнение характеристик двух покемонов.

PokéAPI просит соблюдать fair use и не отправлять лишние повторные запросы. Полученные данные полезно кешировать.

### Rick and Morty API

Документация: [Rick and Morty API](https://rickandmortyapi.com/documentation)

Для публичных GET-запросов ключ не требуется.

Пример:

```text
https://rickandmortyapi.com/api/character/?name=rick
```

API предоставляет:

- персонажей;
- изображения персонажей;
- локации;
- эпизоды;
- фильтрацию;
- пагинацию.

Идеи проектов:

- поиск персонажей;
- фильтр по статусу `alive`, `dead` или `unknown`;
- список эпизодов;
- каталог с пагинацией.

Ответ списка находится в `results`, а информация о страницах находится в объекте `info`.

### Open-Meteo

Документация: [Open-Meteo Documentation](https://open-meteo.com/en/docs)

Для бесплатного некоммерческого использования ключ не требуется. У сервиса есть лимиты запросов и требования к указанию источника данных.

Пример погоды для координат Праги:

```text
https://api.open-meteo.com/v1/forecast?latitude=50.08&longitude=14.44&current=temperature_2m,wind_speed_10m
```

Можно получить:

- текущую температуру;
- скорость ветра;
- почасовой прогноз;
- прогноз на несколько дней;
- исторические данные через отдельные endpoint.

Идеи проектов:

- погодная карточка города;
- прогноз на неделю;
- сравнение погоды в нескольких городах;
- изменение интерфейса в зависимости от погоды.

Для поиска города по названию дополнительно понадобится geocoding: сначала получить координаты, затем запросить прогноз.

### Open Library

Документация: [Open Library APIs](https://openlibrary.org/developers/api)

Для публичного поиска книг ключ не требуется. API предназначено для умеренного количества запросов, образовательных проектов и приложений, связанных с поиском книг.

Пример:

```text
https://openlibrary.org/search.json?q=javascript&limit=5
```

Ответ содержит массив книг в свойстве:

```javascript
data.docs
```

Можно получить:

- название;
- автора;
- год первой публикации;
- ISBN;
- идентификатор обложки.

Идеи проектов:

- поиск книг;
- виртуальная библиотека;
- список избранного;
- поиск книг одного автора.

Open Library просит не использовать API как высоконагруженную базу стороннего коммерческого сервиса и соблюдать ограничения частоты запросов.

### NASA Image and Video Library

Документация: [NASA Images API](https://images.nasa.gov/docs/images.nasa.gov_api_docs.pdf)

Для поиска в библиотеке NASA ключ не требуется. API поддерживает CORS и возвращает JSON.

Пример:

```text
https://images-api.nasa.gov/search?q=moon&media_type=image&page_size=10
```

Можно получить:

- фотографии;
- видео;
- аудио;
- названия;
- описания;
- даты создания;
- идентификаторы материалов.

Идеи проектов:

- галерея космических изображений;
- поиск материалов о Луне или Марсе;
- страница космической миссии;
- случайная подборка изображений.

Структура ответа сложнее, чем у DummyJSON. Результаты находятся внутри `collection.items`, поэтому API хорошо подходит после освоения простых массивов.

### TheMealDB

Документация: [TheMealDB API](https://www.themealdb.com/api.php)

Для разработки и обучения можно использовать тестовый ключ `1`, который является частью URL.

Пример:

```text
https://www.themealdb.com/api/json/v1/1/search.php?s=Arrabiata
```

Доступны:

- поиск блюд;
- категории;
- ингредиенты;
- инструкции;
- изображения;
- случайный рецепт.

Идеи проектов:

- поиск блюд;
- случайный рецепт;
- фильтр по категории;
- страница приготовления блюда.

Тестовый ключ подходит для учебных работ. Перед публикацией настоящего приложения нужно проверить актуальные условия использования и production-доступ.

### Как выбрать API для проекта

Перед началом работы ответьте на вопросы:

1. Нужен ли API key?
2. Можно ли безопасно использовать его во frontend?
3. Поддерживает ли сервер CORS?
4. Какие endpoint доступны?
5. Есть ли поиск и пагинация?
6. Как устроен JSON-ответ?
7. Есть ли изображения?
8. Какой лимит запросов?
9. Разрешено ли использование в учебном или коммерческом проекте?
10. Сохраняет ли API изменяющие запросы?

Начинайте знакомство с нового API не с большого интерфейса, а с одного запроса в Console:

```javascript
async function inspectApi(url) {
  const response = await fetch(url);

  console.log("status:", response.status);
  console.log("ok:", response.ok);

  const data = await response.json();

  console.log(data);
}
```

Сначала изучите структуру ответа, затем выбирайте нужные поля и только после этого создавайте рендер.

## Полезные ссылки

- [Using the Fetch API на MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Response на MDN](https://developer.mozilla.org/en-US/docs/Web/API/Response)
- [HTTP methods на MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [HTTP response status codes на MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [CORS на MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [URLSearchParams на MDN](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [AbortController на MDN](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [DummyJSON Recipes](https://dummyjson.com/docs/recipes)
- [DummyJSON Products](https://dummyjson.com/docs/products)
