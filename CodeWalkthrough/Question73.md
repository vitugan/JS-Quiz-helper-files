### ПИТАННЯ 73. Що буде виведено?

```javascript
async function getData() {
  return await Promise.resolve('I made it!');
}

const data = getData();
console.log(data);
```

- A: `"I made it!"`
- B: `Promise {<resolved>: "I made it!"}`
- C: `Promise {<pending>}`
- D: `undefined`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде (може дещо відрізнятися в різних середовищах):

```
Promise { <pending> }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє фундаментальну властивість асинхронних функцій.

1.  **Пояснення Концепції 1: `async` функції завжди повертають проміс:** Найголовніше правило `async` функцій полягає в тому, що вони **завжди** повертають проміс. 
    -   Якщо ви явно повертаєте значення (наприклад, `return 'Hello'`), це значення буде "загорнуте" в проміс, що успішно вирішився: `Promise.resolve('Hello')`.
    -   Якщо ви повертаєте проміс, функція поверне цей самий проміс.

2.  **Пояснення Концепції 2: Синхронне виконання коду:** Код поза `async` функціями виконується синхронно, рядок за рядком. `console.log(data)` є синхронною операцією.

3.  **Аналіз коду крок за кроком:**
    1.  `const data = getData();` — викликається асинхронна функція `getData()`.
    2.  `getData()` негайно повертає проміс. На цей момент проміс ще не встиг вирішитися (resolve), тому він знаходиться у стані `pending` (очікування).
    3.  Цей проміс у стані `pending` присвоюється змінній `data`.
    4.  `console.log(data);` — синхронний код продовжує своє виконання і негайно виводить в консоль поточне значення `data`. На цей момент `data` — це все ще проміс у стані `pending`.
    5.  Десь у фоновому режимі, майже миттєво, `Promise.resolve('I made it!')` вирішується, і проміс, що зберігається в `data`, переходить у стан `fulfilled`, але ми вже вивели його в консоль.

4.  **Висновок:** Оскільки `console.log` спрацьовує синхронно, він виводить об'єкт промісу в тому стані, в якому він був на момент виклику, тобто `pending`. Щоб отримати доступ до *результату* промісу (`'I made it!'`), потрібно було б використовувати `.then()` або `await`.

    ```javascript
    // Спосіб 1: .then()
    data.then(result => console.log(result));

    // Спосіб 2: await (всередині іншої async функції)
    async function logData() {
      const result = await getData();
      console.log(result);
    }
    logData();
    ```

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Асинхронні функції (`async/await`):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) | [JavaScript.info](https://javascript.info/async-await)
2.  **Об'єкт `Promise`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
