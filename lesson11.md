# Лекция 11. Асинхронность в JavaScript: callback, Promise, async/await и event loop

![](./images/async_and_API.png)

## Цели лекции

После лекции вы сможете:

- объяснить разницу между синхронным и асинхронным кодом;
- описать базовую роль Call Stack, Web APIs, очередей и Event Loop;
- предсказать порядок выполнения task и microtask в простом примере;
- создать Promise и обработать его через `then`, `catch` и `finally`;
- использовать `async/await` и `try/catch/finally`;
- выбирать между последовательным и параллельным выполнением;
- запускать независимые операции через `Promise.all()`;
- объяснить назначение `Promise.allSettled()`;
- показывать состояния `loading`, `success`, `empty` и `error`;
- блокировать повторный запуск и реализовать Retry и Reset.

## Зачем нужна асинхронность

До этой лекции большинство действий завершалось сразу:

```text
пользователь нажал кнопку
-> обработчик изменил DOM
-> пользователь увидел результат
```

Но часть операций требует времени:

- таймер должен дождаться указанной задержки;
- браузер должен получить ответ от сервера;
- файл должен загрузиться;
- пользователь должен разрешить доступ к геолокации;
- несколько независимых частей страницы должны получить данные.

Если во время ожидания заблокировать весь JavaScript, страница перестанет реагировать на клики, ввод и прокрутку. Поэтому браузер позволяет запустить операцию и продолжить выполнение программы, не ожидая результат на месте.

В этой лекции настоящий сервер пока не используется. Задержку и ошибку будем имитировать через `setTimeout()`. В следующей лекции те же принципы будут применены к `fetch` и HTTP.

Главная мысль:

> Асинхронность позволяет начать операцию сейчас, получить результат позже и не блокировать интерфейс во время ожидания.

## Синхронный код

Синхронный код выполняется последовательно. Следующая инструкция начинается только после завершения предыдущей.

Самый простой пример:

```javascript
console.log("1");
console.log("2");
console.log("3");
```

Результат всегда будет таким:

```text
1
2
3
```

Сначала полностью выполняется первая строка, затем вторая и только потом третья. Теперь посмотрим, как тот же принцип проявляется в интерфейсе.

```javascript
const statusElement = document.querySelector("#status");

statusElement.textContent = "Saving...";
statusElement.textContent = "Saved";
```

Браузер выполнит обе строки подряд. Пользователь, скорее всего, увидит только `Saved`, потому что между двумя изменениями нет ожидания.

Последовательность выглядит так:

```text
установить Saving...
-> установить Saved
-> завершить текущий код
-> обновить изображение страницы
```

Синхронное выполнение удобно для быстрых вычислений и обычного изменения DOM. Проблема появляется, если одна инструкция или функция работает долго.

Пока выполняется долгий синхронный код, браузер не может своевременно:

- обработать новый клик;
- прочитать ввод пользователя;
- выполнить callback таймера;
- перерисовать интерфейс.

Поэтому тяжёлая синхронная операция воспринимается как зависшая страница.

## Асинхронный код

Асинхронная операция завершается не сразу. JavaScript запускает её, продолжает выполнять следующий код, а результат обрабатывает позже.

Разметка:

```html
<button id="save-button" type="button">Save</button>
<p id="save-status" aria-live="polite"></p>
```

JavaScript:

```javascript
const saveButton = document.querySelector("#save-button");
const saveStatus = document.querySelector("#save-status");

saveButton.addEventListener("click", function () {
  saveStatus.textContent = "Saving...";

  setTimeout(function () {
    saveStatus.textContent = "Saved";
  }, 1500);

  console.log("The timer has been started");
});
```

После клика произойдёт следующее:

1. Статус изменится на `Saving...`.
2. Браузер зарегистрирует таймер на 1500 миллисекунд.
3. `console.log()` выполнится сразу, не ожидая таймер.
4. Обработчик клика завершится.
5. Не раньше чем через 1500 миллисекунд callback таймера изменит статус на `Saved`.

Важно: `setTimeout()` не создаёт паузу в текущем коде. Он сообщает браузеру, какую функцию нужно выполнить позже.

```text
запустить операцию
-> продолжить выполнение кода
-> получить результат позже
-> обновить интерфейс
```

| Синхронный код                                              | Асинхронный код                                                |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Результат нужен прямо сейчас                    | Результат появится позже                               |
| Следующий шаг ждёт завершения текущего | Остальной код может продолжить работу       |
| Подходит для быстрых действий                  | Подходит для таймеров, событий и запросов |

## Стек вызовов

Чтобы понять, почему это вообще работает, нужно знать, как JavaScript выполняет обычные функции.

Стек вызовов (`Call Stack`) - это место, где JavaScript хранит текущие вызовы функций.

Удобная модель:

- вызвали функцию;
- она попала в стек;
- внутри неё вызвали другую функцию;
- новая функция попала сверху;
- когда внутренняя функция завершилась, она ушла из стека;
- потом выполнение вернулось к предыдущей.

### Простой пример стека

```javascript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  console.log("Done");
}

first();
```

![Схема добавления и удаления функций из стека вызовов](./images/call-stack.svg)

Что здесь происходит:

1. Браузер начинает выполнять файл и создаёт глобальный frame.
2. Вызов `first()` добавляет новый frame сверху.
3. Внутри `first()` вызывается `second()`, поэтому появляется следующий frame.
4. Внутри `second()` вызывается `third()`, и её frame становится верхним.
5. JavaScript всегда выполняет функцию, frame которой находится сверху.
6. После завершения `third()` её frame удаляется.
7. Выполнение возвращается в `second()` на строку после вызова `third()`.
8. Затем завершаются `second()`, `first()` и глобальный код.

Такой порядок называется LIFO: Last In, First Out. Последний добавленный frame удаляется первым.

### Что хранит контекст выполнения

Frame стека, или контекст выполнения, содержит информацию, необходимую конкретному вызову функции:

- аргументы;
- локальные переменные;
- текущее место выполнения;
- место, куда нужно вернуться после `return`;
- значение `this`.

Два вызова одной функции создают два разных frame. У каждого вызова будут собственные аргументы и локальные переменные.

### Call Stack в DevTools

Стек можно увидеть в браузере:

1. Откройте вкладку Sources в DevTools.
2. Поставьте breakpoint внутри `third()`.
3. Перезагрузите страницу.
4. В панели Call Stack найдите последовательность `third -> second -> first`.

Верхняя строка панели показывает функцию, которая выполняется сейчас. Строки ниже показывают, откуда она была вызвана.

Если функции вызывают друг друга слишком глубоко, стек может переполниться. Тогда браузер покажет ошибку `Maximum call stack size exceeded`.

В синхронном коде всё именно так и работает: вызовы идут по цепочке, пока стек не опустеет.

## Цикл событий

Возникает вопрос: как выполнить функцию позже, если JavaScript в каждый момент выполняет только одну задачу?

Здесь уже нужен не только стек вызовов, но и среда браузера вокруг него.

В упрощённой модели есть 4 части:

1. Call Stack - место выполнения текущего кода.
2. Web APIs - таймеры, события, сеть и другие механизмы браузера.
3. Task Queue - очередь готовых задач.
4. Event Loop - механизм координации стека и очередей.

### Web APIs

Когда браузер работает с:

- таймером `setTimeout()`;
- обработчиком события;
- сетевой операцией;

JavaScript не отсчитывает время таймера самостоятельно и не проверяет кнопку в бесконечном цикле. Эту работу выполняет браузер.

Именно браузерные механизмы (`Web APIs`) занимаются:

- таймерами;
- обработкой кликов;
- сетью;
- многими другими внешними вещами.

### Task Queue

Когда асинхронная операция заканчивается, её callback не выполняется мгновенно. Сначала он попадает в очередь задач.

В Task Queue могут ждать callbacks:

- завершившихся таймеров;
- кликов и других событий интерфейса;
- сообщений от некоторых браузерных API.

Task Queue работает как очередь: задача, которая была добавлена раньше, обычно ожидает выполнения раньше. Но даже первая задача не может начать выполняться, пока Call Stack занят.

Обработчики Promise используют отдельную Microtask Queue. Мы рассмотрим её в следующем разделе.

### Event Loop

Event Loop проверяет:

- пуст ли стек;
- есть ли готовые задачи в очереди.

Если стек свободен, `Event Loop` берёт следующую задачу из очереди и запускает её.

Event Loop не прерывает функцию посередине выполнения. Текущий синхронный код выполняется до конца, после чего браузер может перейти к следующей задаче. Это свойство называют run-to-completion.

### Упрощённая схема

```text
JS code -> Call Stack
setTimeout / events -> Web APIs
callback after completion -> Task Queue
Event Loop -> переносит callback в Call Stack, когда стек свободен
```

![Схема движения callback через Web APIs, Task Queue и Event Loop](./images/event-loop.svg)

На схеме показан путь callback таймера:

1. `setTimeout()` вызывается в Call Stack и регистрирует таймер в Web APIs.
2. После окончания задержки браузер добавляет callback в Task Queue.
3. Callback ожидает, пока текущий синхронный код завершится.
4. Event Loop передаёт callback в освободившийся Call Stack.

Важно: Event Loop не выполняет callback сам. Он координирует момент, когда готовая задача может начать выполняться в Call Stack.

### Пошаговый пример с `setTimeout`

```javascript
function main() {
  setTimeout(() => {
    console.log("Hello!");
  }, 2000);

  console.log("Bye!");
}

main();
```

Порядок такой:

1. `main()` попадает в стек.
2. Внутри вызывается `setTimeout(...)`.
3. Браузер регистрирует таймер во `Web APIs`, а сам `setTimeout` заканчивает работу и уходит из стека.
4. Выполняется `console.log("Bye!")`.
5. `main()` завершается, стек становится пустым.
6. Проходит 2 секунды.
7. Callback таймера попадает в `Task Queue`.
8. `Event Loop` видит, что стек пуст, и переносит callback в стек.
9. Выполняется `console.log("Hello!")`.

Из-за этого вывод будет таким:

```text
Bye!
Hello!
```

### Почему `setTimeout(..., 0)` не выполняется сразу

```javascript
console.log("A");

setTimeout(() => {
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

Почему так:

1. `console.log("A")` выполняется сразу.
2. `setTimeout(..., 0)` только регистрирует таймер.
3. `console.log("C")` выполняется сразу.
4. Только после этого, когда стек освобождается, callback попадает в выполнение.

Задержка `0` не означает немедленный вызов. Она означает, что callback можно поставить в очередь без дополнительного ожидания, но выполнить его получится только после освобождения стека.

## Callback-функции

Callback - это функция, переданная в другую функцию как значение. Принимающая функция решает, когда вызвать callback.

Callback не обязательно связан с асинхронностью. Например, `forEach()` вызывает переданную функцию синхронно для каждого элемента:

```javascript
const topics = ["Promise", "async", "await"];

topics.forEach(function (topic) {
  console.log(topic);
});
```

В событиях и таймерах callback вызывается позже.

### Callback события

```javascript
const loadButton = document.querySelector("#load-button");

function handleLoadClick() {
  console.log("Load started");
}

loadButton.addEventListener("click", handleLoadClick);
```

Мы передаём ссылку `handleLoadClick`, но не вызываем функцию самостоятельно. Браузер вызовет её после клика.

Неправильно:

```javascript
loadButton.addEventListener("click", handleLoadClick());
```

Здесь функция запускается сразу, а результат её вызова передаётся в `addEventListener()`.

### Callback таймера

```javascript
function showSavedMessage() {
  console.log("Saved");
}

setTimeout(showSavedMessage, 1000);
```

`showSavedMessage` является callback. `setTimeout()` регистрирует таймер, а браузер вызывает функцию позже.

### Простой пример callback

```javascript
function greet(name, callback) {
  console.log(`Hello, ${name}!`);
  callback();
}

function sayGoodbye() {
  console.log("Goodbye!");
}

greet("Alex", sayGoodbye);
```

Результат:

```text
Hello, Alex!
Goodbye!
```

Функция `greet()` получает два аргумента: имя и callback. Сначала она выводит приветствие, а затем вызывает переданную функцию `sayGoodbye()`.

Обратите внимание: при вызове `greet()` мы передаём функцию `sayGoodbye` без круглых скобок. Если написать `sayGoodbye()`, функция выполнится сразу, ещё до запуска `greet()`.

## Проблема вложенных callback

Один callback читается нормально. Проблема появляется, когда каждый следующий асинхронный шаг можно запустить только после завершения предыдущего.

```javascript
setTimeout(function () {
  console.log("Step 1");

  setTimeout(function () {
    console.log("Step 2");

    setTimeout(function () {
      console.log("Step 3");
    }, 1000);
  }, 1000);
}, 1000);
```

Сначала выполняется `Step 1`, через секунду после него `Step 2`, а затем `Step 3`. Чтобы сохранить такой порядок, каждый следующий таймер пришлось поместить внутрь предыдущего callback.

Код начинает уходить вправо и становится похожим на лестницу. Такая структура получила название callback hell.

### Где это может произойти

Представим оформление заказа в интернет-магазине:

1. Сначала нужно получить данные пользователя.
2. Затем загрузить его корзину.
3. После этого проверить наличие товаров.
4. Затем рассчитать стоимость доставки.
5. Только после этого создать заказ.

Каждый следующий шаг использует результат предыдущего. Если выполнять все операции с помощью callback, код каждого нового действия окажется внутри предыдущего. Чем больше шагов, тем глубже вложенность и тем сложнее читать такой код, обрабатывать ошибки и изменять порядок действий.

Её недостатки:

- код быстро уходит вправо;
- порядок действий сложно изменить;
- обработку ошибок приходится повторять на разных уровнях;
- трудно понять, где начинается и заканчивается каждый шаг;
- функции сложнее переиспользовать отдельно.

Callback остаётся нормальным инструментом для событий и одного простого действия. Для последовательностей асинхронных операций удобнее использовать Promise.

## Промисы (`Promise`)

![](./images/promise.png)

Чтобы решить проблемы вложенности и разрозненной обработки ошибок, в JavaScript появился `Promise`.

### Что такое Promise

**Promise** - это объект, который представляет результат асинхронной операции.

У него есть три состояния:

- `pending` - ожидание;
- `fulfilled` - успешно завершён;
- `rejected` - завершён с ошибкой.

Главная идея:

- операция стартует сейчас;
- результат появится позже;
- `Promise` хранит это обещание будущего результата.

### Как создать Promise

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Данные готовы");
    // reject(new Error("Ошибка загрузки"));
  }, 1000);
});
```

Здесь:

- `resolve(...)` переводит `Promise` в успешное состояние;
- `reject(...)` переводит `Promise` в ошибку.

### then: обработка успешного результата

```javascript
const promise = new Promise((resolve) => {
  setTimeout(() => resolve("Готово"), 1000);
});

promise.then((result) => {
  console.log("Результат:", result);
});
```

Смысл:

> "Когда `Promise` успешно завершится - выполни этот обработчик."

### catch: обработка ошибки

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error("Что-то пошло не так")), 1000);
});

promise
  .then((result) => {
    console.log("Успех:", result);
  })
  .catch((error) => {
    console.log("Ошибка:", error.message);
  });
```

### finally: код, который выполняется в любом случае

```javascript
const promise = new Promise((resolve) => {
  setTimeout(() => resolve("Готово"), 1000);
});

promise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error.message);
  })
  .finally(() => {
    console.log("Операция завершилась");
  });
```

`finally` полезен для действий вроде:

- убрать `loading`;
- разблокировать кнопку;
- остановить индикатор;
- закрыть общий ресурс.

## Почему Promise удобнее callback

Главное преимущество `Promise` - **цепочки**.

```javascript
new Promise((resolve) => {
  setTimeout(() => resolve(1), 500);
})
  .then((value) => {
    console.log("Шаг 1:", value);
    return value + 1;
  })
  .then((value) => {
    console.log("Шаг 2:", value);
    return value + 1;
  })
  .then((value) => {
    console.log("Шаг 3:", value);
  })
  .catch((error) => {
    console.log("Ошибка:", error.message);
  });
```

Плюсы:

- код читается сверху вниз;
- шаги не уходят во вложенность;
- ошибки можно собирать в одном месте;
- каждый шаг может вернуть новый результат дальше по цепочке.

## Важный момент: `then` должен что-то возвращать

Одна из самых частых ошибок новичков - забыть вернуть значение из `then`.

### Правильно

```javascript
Promise.resolve(10)
  .then((value) => {
    return value * 2;
  })
  .then((value) => {
    console.log(value); // 20
  });
```

### Ошибка

```javascript
Promise.resolve(10)
  .then((value) => {
    value * 2; // ничего не вернули
  })
  .then((value) => {
    console.log(value); // undefined
  });
```

Если в `then` ничего не вернуть, следующий шаг получит `undefined`.

## Promise и очередь микрозадач

Теперь мы знаем, что такое Promise и обработчик `then()`. Можно подробнее разобрать, когда этот обработчик будет выполнен.

После завершения асинхронной операции готовый callback должен дождаться выполнения. Браузер использует для этого очереди.

На базовом уровне достаточно различать две очереди:

| Очередь  | Что обычно в неё попадает                       |
| --------------- | -------------------------------------------------------------------- |
| Task Queue      | callbacks таймеров и событий интерфейса    |
| Microtask Queue | обработчики `then`, `catch` и `finally` у Promise |

После завершения текущего синхронного кода браузер сначала выполняет все доступные microtask. Только после этого он берёт следующую task.

Упрощённый порядок:

```text
синхронный код
-> все готовые microtask
-> следующая task
-> возможное обновление интерфейса
```

### Promise и таймер в одном примере

```javascript
console.log("Start");

setTimeout(function () {
  console.log("Timer");
}, 0);

Promise.resolve().then(function () {
  console.log("Promise");
});

console.log("End");
```

Результат:

```text
Start
End
Promise
Timer
```

Разберём код по шагам:

1. `Start` выводится синхронно.
2. `setTimeout()` регистрирует таймер. Его callback позже попадёт в Task Queue.
3. Promise уже выполнен, поэтому обработчик `then()` добавляется в Microtask Queue.
4. `End` выводится синхронно.
5. Синхронный код завершён, поэтому выполняется microtask и выводится `Promise`.
6. После microtask браузер берёт task таймера и выводит `Timer`.

Задержка `0` не меняет приоритет очередей. Она означает, что callback таймера можно поставить в очередь без дополнительного ожидания, но выполнить его раньше синхронного кода и microtask нельзя.

## Как писать свои асинхронные функции

На практике очень полезно иметь маленькие функции, которые возвращают `Promise`.

Например, классическая утилита `wait`:

```javascript
function wait(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}
```

Теперь мы можем строить последовательность шагов:

```javascript
wait(1000)
  .then(() => {
    console.log("Прошла 1 секунда");
    return wait(1000);
  })
  .then(() => {
    console.log("Прошла ещё 1 секунда");
  });
```

Для следующих учебных примеров создадим функцию, которая умеет возвращать данные или имитировать ошибку:

```javascript
function fakeRequest(data, delay, shouldFail = false) {
  return new Promise((resolve, reject) => {
    setTimeout(function () {
      if (shouldFail) {
        reject(new Error("Loading failed"));
        return;
      }

      resolve(data);
    }, delay);
  });
}
```

Параметры:

- `data` - результат успешной операции;
- `delay` - искусственная задержка;
- `shouldFail` - нужно ли имитировать ошибку.

Сначала достаточно понять общий принцип: функция возвращает Promise, который через заданное время вызывает `resolve(data)` или `reject(error)`. Эта учебная функция понадобится в следующих разделах.

## Асинхронные функции

`async/await` не заменяет Promise. Это синтаксис, который позволяет записать работу с Promise более последовательно.

### Ключевое слово `async`

Функция с `async` всегда возвращает Promise.

```javascript
async function loadMessage() {
  return fakeRequest("Ready", 1000);
}

const messagePromise = loadMessage();

console.log(messagePromise);

messagePromise.then(function (message) {
  console.log(message);
});
```

Обратите внимание на эту строку:

```javascript
const messagePromise = loadMessage();
```

Здесь функция `loadMessage()` вызывается, а возвращённый Promise сохраняется в переменную `messagePromise`. В этой переменной пока нет строки `"Ready"`. Она хранит Promise, который позже завершится с этим значением.

Переменная нужна, чтобы отдельно показать возвращённый Promise через `console.log()`, а затем подписаться на его результат через `then()`.

Тот же код можно записать без промежуточной переменной:

```javascript
loadMessage().then(function (message) {
  console.log(message);
});
```

Оба варианта работают одинаково. В учебном примере переменная `messagePromise` помогает увидеть, что вызов `async`-функции возвращает именно Promise, а не готовое значение.

Сначала `messagePromise` находится в состоянии `pending`. Через одну секунду `fakeRequest()` вызывает `resolve("Ready")`, после чего обработчик `then()` получает строку `"Ready"`.

Если `async`-функция вернёт обычное значение, JavaScript автоматически поместит его в успешно выполненный Promise.

В этом примере можно было обойтись без `async` и просто вернуть результат `fakeRequest()`. Польза `async` станет заметна в следующем примере, когда внутри функции появится `await`.

### Ключевое слово `await`

`await` получает результат Promise. Его можно использовать внутри `async`-функции.

```javascript
async function showMessage() {
  console.log("Loading...");

  const message = await fakeRequest("Ready", 1000);

  console.log(message);
}

showMessage();
```

Когда выполнение доходит до `await`:

1. `fakeRequest()` возвращает Promise.
2. `showMessage()` приостанавливается до завершения этого Promise.
3. Остальной JavaScript и интерфейс продолжают работать.
4. После `resolve("Ready")` выполнение `showMessage()` продолжается.
5. Переменная `message` получает строку `"Ready"`.

`await` не блокирует вкладку и не останавливает весь JavaScript. Он приостанавливает только продолжение текущей `async`-функции.

### Один сценарий в двух вариантах

Через `then()`:

```javascript
function showMessage() {
  fakeRequest("Ready", 1000)
    .then(function (message) {
      console.log(message);
    });
}

showMessage();
```

Через `async/await`:

```javascript
async function showMessage() {
  const message = await fakeRequest("Ready", 1000);

  console.log(message);
}

showMessage();
```

Оба варианта работают с одним и тем же Promise. `async/await` не делает операцию быстрее и не меняет порядок очередей. Он меняет только способ записи.

### Последовательные шаги через `await`

```javascript
async function loadUserDashboard() {
  const profile = await fakeRequest(
    { id: 7, name: "Alex" },
    800
  );

  const notifications = await fakeRequest(
    [`Message for user ${profile.id}`],
    600
  );

  console.log(profile);
  console.log(notifications);
}

loadUserDashboard();
```

В этом примере второй шаг использует `profile.id`, поэтому операции должны выполняться последовательно.

Если Promise завершится с ошибкой, `await` не вернёт значение. Вместо этого в `async`-функции возникнет ошибка. Для её обработки используется `try/catch`.

## Обработка ошибок в асинхронном коде

Асинхронная операция может завершиться успешно или с ошибкой. Интерфейс должен корректно обработать оба сценария.

Если ошибку игнорировать:

- пользователь не поймёт, почему данные не появились;
- статус может навсегда остаться `Loading...`;
- кнопка может остаться заблокированной;
- следующий код может начать работать с отсутствующими данными.

### Объект `Error` и `throw`

Объект `Error` хранит информацию об ошибке. Основное сообщение доступно в свойстве `message`.

```javascript
const error = new Error("Profile has no name");

console.log(error.message);
```

Оператор `throw` останавливает обычное выполнение функции и передаёт ошибку ближайшему подходящему обработчику.

```javascript
function validateProfile(profile) {
  if (!profile.name) {
    throw new Error("Profile has no name");
  }

  return profile;
}
```

Так можно превратить некорректный успешный результат в ошибку приложения.

### Ошибка в цепочке Promise

`catch()` обрабатывает две ситуации:

- Promise завершился через `reject(error)`;
- внутри предыдущего `then()` был выполнен `throw error`.

```javascript
fakeRequest({}, 800)
  .then(function (profile) {
    return validateProfile(profile);
  })
  .then(function (profile) {
    console.log(profile.name);
  })
  .catch(function (error) {
    console.log(`Error: ${error.message}`);
  });
```

`fakeRequest()` завершился успешно и передал пустой объект. Но `validateProfile()` выполнил `throw`, поэтому второй `then()` был пропущен, а ошибка попала в `catch()`.

### `try/catch` с `async/await`

С `async/await` асинхронную операцию помещают в блок `try`.

```javascript
async function getProfile(shouldFail = false) {
  try {
    const profile = await fakeRequest(
      { name: "Alex", role: "Frontend student" },
      1000,
      shouldFail
    );

    return validateProfile(profile);
  } catch (error) {
    console.log(`Error: ${error.message}`);
    return null;
  }
}
```

Если Promise после `await` перейдёт в состояние `rejected`, выполнение блока `try` остановится и продолжится внутри `catch`.

В примере `catch` возвращает `null`. Вызывающий код должен учитывать, что профиль может отсутствовать.

### `finally` и состояние интерфейса

Блок `finally` выполняется после `try` и `catch` независимо от результата. Это подходящее место для общей завершающей логики.

Разметка:

```html
<button id="load-profile" type="button">Load profile</button>
<p id="load-status" aria-live="polite"></p>
```

JavaScript:

```javascript
const loadProfileButton = document.querySelector("#load-profile");
const loadStatus = document.querySelector("#load-status");

async function loadProfileIntoPage(shouldFail = false) {
  loadProfileButton.disabled = true;
  loadStatus.textContent = "Loading profile...";

  try {
    const profile = await fakeRequest(
      { name: "Alex", role: "Frontend student" },
      1000,
      shouldFail
    );

    validateProfile(profile);
    loadStatus.textContent = `${profile.name}: ${profile.role}`;
  } catch (error) {
    loadStatus.textContent = `Error: ${error.message}`;
  } finally {
    loadProfileButton.disabled = false;
  }
}

loadProfileButton.addEventListener("click", function () {
  loadProfileIntoPage(false);
});
```

Последовательность состояний:

```text
кнопка нажата
-> кнопка disabled
-> Loading profile...
-> success или error
-> finally
-> кнопка снова активна
```

Не дублируйте разблокировку кнопки отдельно в `try` и `catch`. `finally` гарантирует выполнение общего действия в обоих сценариях.

### Почему внешний `try/catch` не ловит ошибку таймера

Этот код не обработает ошибку:

```javascript
try {
  setTimeout(function () {
    throw new Error("Timer failed");
  }, 0);
} catch (error) {
  console.log(error.message);
}
```

Блок `try/catch` завершается во время текущей задачи. Callback таймера запускается позже, уже в другой задаче.

Чтобы такая ошибка была частью управляемого асинхронного сценария, Promise должен завершиться через `reject()`. Наша функция `fakeRequest()` уже умеет это делать:

```javascript
async function run() {
  try {
    await fakeRequest(null, 1000, true);
  } catch (error) {
    console.log(error.message);
  }
}

run();
```

## Последовательное и параллельное выполнение

Оператор `await` легко заставляет писать все операции по очереди. Но последовательное выполнение нужно не всегда.

- Последовательные операции зависят друг от друга.
- Независимые операции можно запустить одновременно.

### Последовательное выполнение

Сначала получим профиль, а затем используем `profile.id` для загрузки настроек:

```javascript
async function loadUserPage() {
  const profile = await fakeRequest(
    { id: 7, name: "Alex" },
    1000
  );

  const settings = await fakeRequest(
    { userId: profile.id, theme: "dark" },
    800
  );

  console.log(profile);
  console.log(settings);
}

loadUserPage();
```

Вторая операция не может начаться раньше, потому что ей нужен `profile.id`. Общее время будет примерно равно сумме задержек:

```text
1000 ms + 800 ms = около 1800 ms
```

### Независимые операции, запущенные последовательно

Теперь загрузим три независимых блока:

```javascript
async function loadDashboardSlowly() {
  const profile = await fakeRequest({ name: "Alex" }, 1000);
  const notifications = await fakeRequest(["New message"], 700);
  const statistics = await fakeRequest({ completed: 8 }, 1200);

  console.log(profile, notifications, statistics);
}
```

Операции не используют результаты друг друга, но из-за трёх `await` запускаются последовательно. Общее время будет около 2900 миллисекунд.

```text
1000 ms + 700 ms + 1200 ms = около 2900 ms
```

### Параллельное выполнение через `Promise.all()`

`Promise.all()` принимает массив Promise и возвращает один общий Promise.

```javascript
async function loadDashboard() {
  const [profile, notifications, statistics] = await Promise.all([
    fakeRequest({ name: "Alex" }, 1000),
    fakeRequest(["New message"], 700),
    fakeRequest({ completed: 8 }, 1200),
  ]);

  console.log(profile);
  console.log(notifications);
  console.log(statistics);
}

loadDashboard();
```

Все три вызова `fakeRequest()` происходят сразу. Общий Promise завершится, когда завершатся все операции.

Общее время определяется самой медленной операцией:

```text
max(1000 ms, 700 ms, 1200 ms) = около 1200 ms
```

Результаты сохраняют порядок исходного массива. Переменная `profile` получает результат первого Promise, даже если этот Promise завершился позже второго.

### Ошибка внутри `Promise.all()`

Если хотя бы одна операция завершается через `reject()`, общий Promise также становится `rejected`.

```javascript
async function loadDashboard() {
  try {
    const results = await Promise.all([
      fakeRequest({ name: "Alex" }, 1000),
      fakeRequest(null, 700, true),
      fakeRequest({ completed: 8 }, 1200),
    ]);

    console.log(results);
  } catch (error) {
    console.log(`Dashboard error: ${error.message}`);
  }
}
```

`Promise.all()` подходит, когда интерфейсу нужны все результаты. Если без одного блока общий сценарий не имеет смысла, ошибку обрабатывают целиком.

Важно: ошибка общего Promise не отменяет остальные уже запущенные операции. Они продолжают выполняться, но их результаты больше не попадут в успешный результат `Promise.all()`.

### Независимые результаты через `Promise.allSettled()`

Если каждый блок можно показать независимо, ошибка уведомлений не должна скрывать профиль и статистику. Для такого сценария существует `Promise.allSettled()`.

```javascript
async function loadIndependentWidgets() {
  const results = await Promise.allSettled([
    fakeRequest({ name: "Alex" }, 1000),
    fakeRequest(null, 700, true),
    fakeRequest({ completed: 8 }, 1200),
  ]);

  console.log(results);
}
```

Общий Promise всегда завершается успешно и возвращает описание результата каждой операции.

Успешный элемент:

```javascript
const fulfilledResult = {
  status: "fulfilled",
  value: { name: "Alex" },
};
```

Элемент с ошибкой:

```javascript
const rejectedResult = {
  status: "rejected",
  reason: new Error("Loading failed"),
};
```

Поэтому перед чтением `value` или `reason` нужно проверить `status`.

| Метод               | Когда использовать                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `Promise.all()`        | Нужны все результаты, общая ошибка обрабатывается целиком |
| `Promise.allSettled()` | Каждый результат можно показать независимо                            |

## Демонстрация: Async Dashboard

Сейчас соберём маленький пример, который очень похож на реальную frontend-задачу.

Идея:

- пользователь нажимает кнопку `Load dashboard`;
- параллельно загружаются профиль, уведомления и статистика;
- во время загрузки интерфейс показывает статус;
- при ошибке пользователь получает понятное сообщение;
- повторный клик во время загрузки блокируется.

### Разметка

```html
<button id="load-dashboard" type="button">Load dashboard</button>
<button id="load-error" type="button">Load with error</button>

<p id="dashboard-status" aria-live="polite"></p>
<section id="dashboard-result"></section>
```

### Подготовка DOM-элементов

```javascript
const loadButton = document.querySelector("#load-dashboard");
const errorButton = document.querySelector("#load-error");
const statusElement = document.querySelector("#dashboard-status");
const resultElement = document.querySelector("#dashboard-result");

let isLoading = false;

function setStatus(state, message) {
  statusElement.dataset.state = state;
  statusElement.textContent = message;
}

function clearResult() {
  resultElement.textContent = "";
}

function setLoadingState(loading) {
  loadButton.disabled = loading;
  errorButton.disabled = loading;
}
```

### Имитация асинхронных шагов

```javascript
function loadProfile() {
  return fakeRequest({
    name: "Alex",
    city: "Prague",
  }, 1000);
}

function loadNotifications(shouldFail = false) {
  return fakeRequest([
    "New lesson available",
    "Homework deadline tomorrow",
  ], 700, shouldFail);
}

function loadStatistics() {
  return fakeRequest({
    completedLessons: 8,
    totalLessons: 16,
  }, 1200);
}
```

### Рендер результата

```javascript
function renderDashboard(profile, notifications, statistics) {
  const notificationsText = notifications.length === 0
    ? "No notifications"
    : `${notifications.length} notifications`;

  resultElement.textContent = [
    `${profile.name}, ${profile.city}`,
    notificationsText,
    `${statistics.completedLessons} of ${statistics.totalLessons} lessons completed`,
  ].join(" | ");
}
```

### Основная логика

```javascript
async function loadDashboard(shouldFail = false) {
  if (isLoading) return;

  isLoading = true;
  setLoadingState(true);
  setStatus("loading", "Loading dashboard...");
  clearResult();

  try {
    const [profile, notifications, statistics] = await Promise.all([
      loadProfile(),
      loadNotifications(shouldFail),
      loadStatistics(),
    ]);

    renderDashboard(profile, notifications, statistics);
    setStatus("success", "Dashboard loaded");
  } catch (error) {
    setStatus("error", `Error: ${error.message}`);
  } finally {
    isLoading = false;
    setLoadingState(false);
  }
}

loadButton.addEventListener("click", () => loadDashboard(false));
errorButton.addEventListener("click", () => loadDashboard(true));
```

### Что здесь важно понять

Этот пример важен не из-за конкретных данных, а из-за паттерна:

1. В начале блокируем интерфейс.
2. Показываем `loading`.
3. Параллельно запускаем независимые операции.
4. На успехе - рендерим результат.
5. На ошибке - показываем понятный статус.
6. В `finally` возвращаем кнопки в рабочее состояние.

Это тот же самый каркас, который позже будет использоваться с `fetch`.

## Частые ошибки новичков

### 1) Думать, что `setTimeout` блокирует код

Нет. `setTimeout` лишь регистрирует таймер. Код после него выполняется сразу.

### 2) Думать, что `await` замораживает страницу

Нет. `await` делает паузу только внутри текущей `async`-функции.

### 3) Забывать `return` в `.then()`

Тогда следующий шаг получает `undefined`.

### 4) Писать всё последовательно, даже если можно параллельно

Плохо:

```javascript
const a = await loadProfile();
const b = await loadNotifications();
const c = await loadStatistics();
```

Если шаги независимы, это медленнее, чем нужно.

Лучше:

```javascript
const [a, b, c] = await Promise.all([
  loadProfile(),
  loadNotifications(),
  loadStatistics(),
]);
```

### 5) Не использовать `finally` для восстановления UI

Если в `catch` забыли вернуть кнопку в рабочее состояние, интерфейс может остаться заблокированным.

### 6) Не защищать действие от повторного запуска

Если пользователь нажмёт кнопку 5 раз подряд, вы можете получить 5 асинхронных сценариев одновременно.

### 7) Ловить не ту ошибку и не там

Внешний `try/catch` не ловит ошибку из будущего callback таймера.

### 8) Смешивать бизнес-логику и UI без структуры

Если в одной функции сразу:

- логика данных;
- таймеры;
- `DOM`;
- статусы;
- обработка ошибок;

код быстро становится трудным для чтения. Даже в маленьких учебных проектах полезно разделять:

- асинхронные функции;
- функции рендера;
- обработчики событий.

## Заключение

В этой лекции вы разобрали фундамент асинхронности в JavaScript:

- поняли разницу между синхронным и асинхронным кодом;
- увидели, почему браузер не должен блокировать интерфейс;
- познакомились с `call stack`, `task queue`, `event loop`;
- разобрали `callback`, `Promise`, `async/await`;
- научились ловить ошибки через `.catch()` и `try/catch/finally`;
- увидели разницу между последовательным и параллельным выполнением;
- сравнили `Promise.all()` и `Promise.allSettled()`;
- разобрали состояния `loading`, `success`, `empty` и `error`;
- собрали учебный Async Dashboard с блокировкой повторного запуска.

Самое важное, что нужно вынести:

> Асинхронность помогает управлять ожиданием, состоянием интерфейса и порядком выполнения операций.

В следующей лекции мы возьмём этот фундамент и перенесём его на реальные сетевые запросы: `HTTP`, `fetch`, `JSON` и работу с `API`.

## Чек-лист после лекции

После этой лекции вы должны уметь:

- объяснить разницу между синхронным и асинхронным кодом;
- объяснить, почему `setTimeout(..., 0)` не выполняется мгновенно;
- понимать базовую роль `call stack`, `Web APIs`, `task queue`, `event loop`;
- написать функцию, которая возвращает `Promise`;
- использовать `then`, `catch`, `finally`;
- переписать Promise-цепочку в `async/await`;
- обрабатывать ошибку через `try/catch`;
- запускать шаги последовательно и параллельно;
- выбирать между `Promise.all()` и `Promise.allSettled()`;
- различать `empty` и `error`;
- реализовать `loading`, Retry, Reset и защиту от повторного запуска.

## Практика

Соберите небольшой интерфейс загрузки профиля студента. Данные студента и список его курсов должны загружаться параллельно через `fakeRequest()`.

В практике будет:

- одна кнопка;
- один статус;
- один элемент для результата;
- два независимых Promise;
- один общий `Promise.all()`.

### Начальная разметка

```html
<button id="load-student" type="button">Load student</button>
<p id="student-status">Ready</p>
<p id="student-result"></p>
```

### Данные

```javascript
const studentData = {
  name: "Alex",
  email: "alex@example.com",
};

const coursesData = [
  "JavaScript",
  "Vite",
  "DOM",
];

const shouldFail = false;
```

Для имитации загрузки используйте готовую функцию:

```javascript
function fakeRequest(data, delay, shouldFail = false) {
  return new Promise((resolve, reject) => {
    setTimeout(function () {
      if (shouldFail) {
        reject(new Error("Loading failed"));
        return;
      }

      resolve(data);
    }, delay);
  });
}
```

### Задача 1. Найти элементы

Получите через `document.querySelector()`:

- кнопку `#load-student`;
- статус `#student-status`;
- результат `#student-result`.

Сохраните элементы в отдельные переменные.

### Задача 2. Создать функции загрузки

Создайте две функции:

```javascript
function loadStudent() {

}

function loadCourses(shouldFail) {

}
```

`loadStudent()` должна вернуть:

```javascript
fakeRequest(studentData, 800)
```

`loadCourses()` должна вернуть:

```javascript
fakeRequest(coursesData, 1200, shouldFail)
```

Обратите внимание: функции ничего не выводят на страницу. Они только возвращают Promise.

### Задача 3. Создать основную функцию

Создайте асинхронную функцию:

```javascript
async function loadStudentProfile() {

}
```

В начале функции:

- заблокируйте кнопку;
- установите статус `Loading...`;
- очистите предыдущий результат.

### Задача 4. Запустить операции параллельно

Внутри `try` одновременно запустите `loadStudent()` и `loadCourses()`.

Используйте:

```javascript
const [student, courses] = await Promise.all([
  loadStudent(),
  loadCourses(shouldFail),
]);
```

После завершения `student` должен содержать объект студента, а `courses` - массив курсов.

### Задача 5. Показать результат

После успешной загрузки выведите через `textContent`:

```text
Alex, alex@example.com | Courses: JavaScript, Vite, DOM
```

Для объединения массива используйте:

```javascript
courses.join(", ")
```

Статус измените на:

```text
Student loaded
```

### Задача 6. Обработать ошибку

Добавьте `catch`.

Если один из Promise завершится с ошибкой:

- установите статус `Error: Loading failed`;
- оставьте результат пустым.

Для проверки ошибки измените:

```javascript
const shouldFail = true;
```

### Задача 7. Разблокировать кнопку

Добавьте `finally`.

Внутри `finally` снова сделайте кнопку активной. Она должна разблокироваться и после успеха, и после ошибки.

### Задача 8. Запустить практику по клику

Добавьте обработчик `click` для кнопки `#load-student`.

После клика должна запускаться функция:

```javascript
loadStudentProfile();
```

### Ожидаемая последовательность

```text
клик
-> кнопка disabled
-> Loading...
-> два fakeRequest запускаются одновременно
-> Student loaded или Error: Loading failed
-> кнопка снова активна
```

Ответьте на вопрос: почему успешная загрузка занимает примерно `1200` миллисекунд, а не `2000`?

## Домашняя работа

Создайте простой интерфейс загрузки пользователя. В этой работе нужен только один асинхронный запрос.

### Начальная разметка

```html
<button id="load-user" type="button">Load user</button>
<p id="status">Ready</p>
<p id="result"></p>
```

### Данные пользователя

```javascript
const userData = {
  name: "Alex",
  email: "alex@example.com",
  city: "Prague",
};
```

Для проверки ошибки используйте переменную:

```javascript
const shouldFail = false;
```

Выполните десять небольших задач.

### Задача 1. Найти элементы

Получите через `document.querySelector()`:

- кнопку `#load-user`;
- элемент `#status`;
- элемент `#result`.

Сохраните их в отдельные переменные.

### Задача 2. Добавить `fakeRequest()`

Перенесите в работу функцию `fakeRequest()` из практики:

```javascript
fakeRequest(data, delay, shouldFail)
```

Она должна вернуть Promise и через заданное время вызвать `resolve(data)` или `reject(error)`.

### Задача 3. Создать асинхронную функцию

Создайте функцию:

```javascript
async function loadUser() {

}
```

Вся логика загрузки пользователя будет находиться внутри неё.

### Задача 4. Показать начало загрузки

В начале `loadUser()`:

- установите текст статуса `Loading...`;
- очистите предыдущий результат;
- заблокируйте кнопку.

Используйте `textContent` и свойство `disabled`.

### Задача 5. Добавить `try/catch/finally`

Поместите асинхронную операцию в конструкцию:

```javascript
try {

} catch (error) {

} finally {

}
```

### Задача 6. Получить пользователя

Внутри `try` вызовите `fakeRequest()` через `await`.

Передайте в функцию:

- `userData`;
- задержку `1000`;
- переменную `shouldFail`.

Сохраните полученный результат в переменную `user`.

### Задача 7. Показать результат

После успешной загрузки выведите через `textContent`:

```text
Alex, alex@example.com, Prague
```

Измените статус на:

```text
User loaded
```

Не используйте `innerHTML`.

### Задача 8. Обработать ошибку

Внутри `catch` выведите в статус:

```text
Error: Loading failed
```

Результат при ошибке должен оставаться пустым.

### Задача 9. Разблокировать кнопку

Внутри `finally` снова сделайте кнопку активной.

Кнопка должна разблокироваться и после успеха, и после ошибки.

### Задача 10. Добавить обработчик события

Добавьте обработчик `click` для кнопки `#load-user`.

После клика должна запускаться функция:

```javascript
loadUser();
```

### Проверка успешного сценария

Оставьте:

```javascript
const shouldFail = false;
```

После клика должно произойти следующее:

1. Кнопка блокируется.
2. Появляется `Loading...`.
3. Через одну секунду отображаются данные пользователя.
4. Статус меняется на `User loaded`.
5. Кнопка снова становится активной.

### Проверка ошибки

Измените значение:

```javascript
const shouldFail = true;
```

После клика должно произойти следующее:

1. Кнопка блокируется.
2. Появляется `Loading...`.
3. Через одну секунду появляется `Error: Loading failed`.
4. Результат остаётся пустым.
5. Кнопка снова становится активной.

### Самопроверка

Перед сдачей убедитесь, что:

- используется одна функция `fakeRequest()`;
- основной сценарий написан через `async/await`;
- ошибка обрабатывается через `try/catch`;
- кнопка разблокируется в `finally`;
- данные выводятся через `textContent`;
- переключение `shouldFail` позволяет проверить оба сценария.

## Полезные ссылки

- [Call Stack на MDN](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)
- [Модель выполнения JavaScript на MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
- [Подробно о microtask и Event Loop на MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide/In_depth)
