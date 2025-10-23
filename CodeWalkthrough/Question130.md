### ПИТАННЯ 130. Що буде виведено?

```javascript
const myPromise = Promise.resolve('Woah some cool data');

(async () => {
  try {
    console.log(await myPromise);
  } catch {
    throw new Error(`Oops didn't work`);
  } finally {
    console.log('Oh finally!');
  }
})();
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Woah some cool data
Oh finally!
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Конструкція `try...catch...finally` призначена для обробки помилок.
    *   Блок `try` містить код, який може потенційно викликати помилку.
    *   Блок `catch` виконується тільки якщо в `try` сталася помилка.
    *   Блок `finally` виконується *завжди* після `try` (і `catch`, якщо він був), незалежно від того, чи була помилка.

2.  **Пояснення Концепції 2:** Проміс `myPromise` є вже вирішеним (resolved) зі значенням `'Woah some cool data'`.
    *   У блоці `try` ми очікуємо (`await`) на результат `myPromise`. Оскільки проміс успішний, `await` повертає його значення, і `console.log` виводить `'Woah some cool data'`.
    *   Оскільки в блоці `try` не виникло жодної помилки, блок `catch` повністю ігнорується.
    *   Після завершення `try`, виконується блок `finally`, і в консоль виводиться `'Oh finally!'`.

3.  **Висновок:** Код у `try` виконується успішно, виводячи дані з промісу. Блок `catch` пропускається. Блок `finally` виконується в будь-якому випадку, виводячи своє повідомлення.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Обробка помилок з `try...catch...finally`:** [try...catch - javascript.info](https://javascript.info/try-catch) | [try...catch - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
2.  **Асинхронність з `async/await`:** [Async/await - javascript.info](https://javascript.info/async-await) | [async function - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
