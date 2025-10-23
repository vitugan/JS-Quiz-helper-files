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

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `try...catch...finally`:** Яке призначення кожного з блоків: `try`, `catch` та `finally`?
2.  **Про Стан Промісу:** Проміс `myPromise` є успішно вирішеним (resolved) чи відхиленим (rejected)?
3.  **Про Блок `catch`:** Чи буде виконано блок `catch` у цьому випадку? Чому?
4.  **Про Блок `finally`:** Чи залежить виконання блоку `finally` від того, чи була помилка в блоці `try`?