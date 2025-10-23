### ПИТАННЯ 102. Яким буде значення `output`?

```javascript
const myPromise = () => Promise.resolve('I have resolved!');

function firstFunction() {
  myPromise().then(res => console.log(res));
  console.log('second');
}

async function secondFunction() {
  console.log(await myPromise());
  console.log('second');
}

firstFunction();
secondFunction();
```

- A: `I have resolved!`, `second` and `I have resolved!`, `second`
- B: `second`, `I have resolved!` and `second`, `I have resolved!`
- C: `I have resolved!`, `second` and `second`, `I have resolved!`
- D: `second`, `I have resolved!` and `I have resolved!`, `second`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
second
I have resolved!
I have resolved!
second
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє різницю в поведінці `.then()` та `await`.

1.  **Пояснення Концепції 1: Цикл подій та мікрозавдання:** Коли проміс вирішується, його колбек (`.then`, `.catch`, `.finally`) не виконується негайно. Він додається до черги мікрозавдань (microtask queue). Цикл подій обробить цю чергу і виконає всі мікрозавдання *після* того, як поточний синхронний код завершиться, але *перед* наступним макрозавданням (наприклад, `setTimeout`).

2.  **Пояснення Концепції 2: `await`:** Ключове слово `await` можна використовувати лише всередині `async` функції. Воно **призупиняє** виконання `async` функції доти, доки проміс не буде вирішено, і повертає його результат. Весь код, що йде після `await`, чекатиме.

3.  **Аналіз виклику `firstFunction()`:**
    1.  Викликається `firstFunction()`.
    2.  Викликається `myPromise()`, який повертає вирішений проміс.
    3.  `.then(res => console.log(res))` — колбек `res => console.log(res)` додається до черги мікрозавдань. Він **не виконується одразу**.
    4.  Синхронний код продовжується: `console.log('second')`. В консоль виводиться `second`.
    5.  `firstFunction()` завершує свою роботу.

4.  **Аналіз виклику `secondFunction()`:**
    1.  Викликається `secondFunction()`.
    2.  `await myPromise()` — виконання `secondFunction` **призупиняється** до вирішення промісу. Оскільки `myPromise` вирішується майже миттєво, `await` отримує значення `'I have resolved!'`.
    3.  `console.log(...)` отримує це значення. В консоль виводиться `I have resolved!`.
    4.  Виконання `secondFunction` продовжується: `console.log('second')`. В консоль виводиться `second`.

5.  **Загальний порядок:**
    1.  `firstFunction()`: `console.log('second')` -> `second`.
    2.  `firstFunction()` завершується. Стек майже порожній. Рушій перевіряє чергу мікрозавдань.
    3.  З черги мікрозавдань береться колбек від `.then()` з `firstFunction`. `console.log(res)` -> `I have resolved!`.
    4.  `secondFunction()`: `await` чекає, потім `console.log(...)` -> `I have resolved!`.
    5.  `secondFunction()`: `console.log('second')` -> `second`.

    **Помилка в аналізі!** `await` також працює з чергою мікрозавдань. Коли `await` бачить проміс, він призупиняє функцію і дозволяє іншому синхронному коду виконатися. Давайте виправимо:

    **Правильний аналіз:**
    1.  Викликається `firstFunction()`. `console.log('second')` виводить `second`. Колбек для `.then()` ставиться в чергу мікрозавдань.
    2.  Викликається `secondFunction()`. `await` бачить проміс. Виконання `secondFunction` призупиняється. Частина після `await` також ставиться в чергу мікрозавдань.
    3.  Синхронний код завершено. Рушій обробляє чергу мікрозавдань:
        -   Виконується колбек з `firstFunction`: `console.log(...)` -> `I have resolved!`.
        -   Виконується продовження `secondFunction`: `console.log(...)` -> `I have resolved!`.
        -   Виконується наступний рядок `secondFunction`: `console.log('second')` -> `second`.

6.  **Висновок:** `second`, `I have resolved!`, `I have resolved!`, `second`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Цикл подій та черга мікрозавдань:** [JavaScript.info (Event loop)](https://javascript.info/event-loop)
2.  **`async/await`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
