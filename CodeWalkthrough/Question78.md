### ПИТАННЯ 78. Що буде виведено?

```javascript
const add = () => {
  const cache = {};
  return num => {
    if (num in cache) {
      return `From cache! ${cache[num]}`;
    } else {
      const result = num + 10;
      cache[num] = result;
      return `Calculated! ${result}`;
    }
  };
};

const addFunction = add();
console.log(addFunction(10));
console.log(addFunction(10));
console.log(addFunction(5 * 2));
```

- A: `Calculated! 20` `Calculated! 20` `Calculated! 20`
- B: `Calculated! 20` `From cache! 20` `Calculated! 20`
- C: `Calculated! 20` `From cache! 20` `From cache! 20`
- D: `Calculated! 20` `From cache! 20` `Error`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Calculated! 20
From cache! 20
From cache! 20
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє патерн "мемоізація" за допомогою замикань.

1.  **Пояснення Концепції 1: Замикання (**Closure**):** Функція `add` повертає іншу функцію. Ця внутрішня функція має доступ до змінних своєї зовнішньої функції (`add`), навіть після того, як зовнішня функція завершила свою роботу. У нашому випадку, внутрішня функція "замикає" в собі об'єкт `cache` і зберігає доступ до нього між викликами.

2.  **Пояснення Концепції 2: Мемоізація (**Memoization**):** Це техніка оптимізації, при якій результати виконання "дорогих" функцій зберігаються (кешуються). При повторному виклику функції з тими самими аргументами, результат береться з кешу, а не обчислюється заново. Об'єкт `cache` якраз і слугує цим кешем.

3.  **Аналіз коду крок за кроком:**
    1.  `const addFunction = add();` — викликається функція `add`. Вона створює порожній об'єкт `cache = {}` і повертає внутрішню функцію. `addFunction` тепер посилається на цю внутрішню функцію, яка має доступ до `cache`.

    2.  `console.log(addFunction(10));` — перший виклик.
        -   `num` дорівнює `10`.
        -   Умова `if (10 in cache)` є хибною, оскільки `cache` ще порожній.
        -   Виконується блок `else`: `result` стає `20`, `cache[10]` встановлюється в `20`. `cache` тепер `{ 10: 20 }`.
        -   Повертається і виводиться `Calculated! 20`.

    3.  `console.log(addFunction(10));` — другий виклик.
        -   `num` знову `10`.
        -   Умова `if (10 in cache)` є істинною, оскільки `cache` вже містить ключ `10`.
        -   Повертається і виводиться `From cache! 20`.

    4.  `console.log(addFunction(5 * 2));` — третій виклик.
        -   Вираз `5 * 2` обчислюється *до* виклику функції. Він дорівнює `10`.
        -   Фактично, ми знову викликаємо `addFunction(10)`.
        -   Умова `if (10 in cache)` є істинною.
        -   Повертається і виводиться `From cache! 20`.

4.  **Висновок:** Завдяки замиканню, об'єкт `cache` живе між викликами `addFunction`. Це дозволяє кешувати результати і уникати повторних обчислень для однакових вхідних даних.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Замикання (Closures):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) | [JavaScript.info](https://javascript.info/closure)
2.  **Мемоізація (Memoization):** [Wikipedia](https://en.wikipedia.org/wiki/Memoization) | [freeCodeCamp (Understanding Memoization in JavaScript)](https://www.freecodecamp.org/news/understanding-memoize-in-javascript-51d07d19430e/)
