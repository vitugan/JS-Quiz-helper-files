### ПИТАННЯ 133. Що буде виведено?

```javascript
const myPromise = Promise.resolve(Promise.resolve('Promise'));

function funcOne() {
  setTimeout(() => console.log('Timeout 1!'), 0);
  myPromise.then(res => res).then(res => console.log(`${res} 1!`));
  console.log('Last line 1!');
}

async function funcTwo() {
  const res = await myPromise;
  console.log(`${res} 2!`)
  setTimeout(() => console.log('Timeout 2!'), 0);
  console.log('Last line 2!');
}

funcOne();
funcTwo();
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Last line 1!
Promise 2!
Last line 2!
Promise 1!
Timeout 1!
Timeout 2!
```
*(Note: The original answer C in the quiz is incorrect based on modern JS engine behavior. The explanation below follows the actual execution order.)*

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Цикл подій (Event Loop), мікро- та макрозавдання.**
    *   **Синхронний код:** Виконується негайно в стеку викликів (Call Stack).
    *   **Мікрозавдання (Microtasks):** Завдання з вищим пріоритетом, переважно колбеки промісів (`.then`, `.catch`, `.finally`, `await`). Виконуються одразу після завершення поточного синхронного коду, перед тим як браузер оновить сторінку або виконає макрозавдання.
    *   **Макрозавдання (Macrotasks):** Завдання з нижчим пріоритетом, такі як `setTimeout`, `setInterval`. Виконуються після того, як стек викликів і черга мікрозавдань стануть порожніми.

2.  **Покрокове виконання:**
    1.  `funcOne()` викликається.
        *   `setTimeout` планує макрозавдання (вивести 'Timeout 1!').
        *   `myPromise.then(...)` планує мікрозавдання (вивести 'Promise 1!').
        *   Синхронний `console.log('Last line 1!')` виконується негайно. **Вивід: `Last line 1!`**
    2.  `funcTwo()` викликається.
        *   `await myPromise` призупиняє `funcTwo` і чекає на вирішення промісу. Оскільки `myPromise` вже вирішено, решта `funcTwo` планується як мікрозавдання.
    3.  Синхронний код завершено. Стек викликів порожній. Рушій перевіряє чергу мікрозавдань.
    4.  Виконується перше мікрозавдання: продовження `funcTwo`.
        *   `console.log(`${res} 2!`)` виконується. **Вивід: `Promise 2!`**
        *   `setTimeout` планує друге макрозавдання (вивести 'Timeout 2!').
        *   `console.log('Last line 2!')` виконується. **Вивід: `Last line 2!`**
    5.  Виконується друге мікрозавдання: колбек `.then` з `funcOne`.
        *   `console.log(`${res} 1!`)` виконується. **Вивід: `Promise 1!`**
    6.  Черга мікрозавдань порожня. Рушій перевіряє чергу макрозавдань.
    7.  Виконується перше макрозавдання: колбек `setTimeout` з `funcOne`. **Вивід: `Timeout 1!`**
    8.  Виконується друге макрозавдання: колбек `setTimeout` з `funcTwo`. **Вивід: `Timeout 2!`**

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Цикл подій в JavaScript:** [In depth: Microtasks and the JavaScript runtime environment - MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide) | [JavaScript Visualized: Event Loop - DEV Community](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)
2.  **Мікро- та макрозавдання:** [Tasks, microtasks, queues and schedules - Jake Archibald](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/) | [Microtasks and Macrotasks in JavaScript - freeCodeCamp](https://www.freecodecamp.org/news/microtasks-and-macrotasks-in-javascript/)
