### ПИТАННЯ 68. Що буде виведено?

```javascript
console.log(Number(2) === Number(2));
console.log(Boolean(false) === Boolean(false));
console.log(Symbol('foo') === Symbol('foo'));
```

- A: `true`, `true`, `false`
- B: `false`, `true`, `false`
- C: `true`, `false`, `true`
- D: `true`, `true`, `true`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
true
true
false
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє особливості примітивних типів та символів.

1.  **Пояснення Концепції 1: Функції-обгортки без `new`:** Коли `Number()` та `Boolean()` викликаються як звичайні функції (без ключового слова `new`), вони працюють як перетворювачі типів і повертають **примітивні** значення, а не об'єкти.
    -   `Number(2)` повертає примітивне число `2`.
    -   `Boolean(false)` повертає примітивне булеве значення `false`.

2.  **Пояснення Концепції 2: Унікальність `Symbol`:** Головна ідея символів (`Symbol`) — створення абсолютно унікальних значень. Кожен виклик `Symbol()` створює новий, унікальний символ, який не дорівнює жодному іншому символу, навіть якщо їм передати однаковий опис.

3.  **Аналіз коду крок за кроком:**
    1.  `console.log(Number(2) === Number(2));`
        -   `Number(2)` повертає примітив `2`.
        -   Вираз стає `console.log(2 === 2)`.
        -   Примітиви порівнюються за значенням. `2` дорівнює `2`, тому виводиться `true`.

    2.  `console.log(Boolean(false) === Boolean(false));`
        -   `Boolean(false)` повертає примітив `false`.
        -   Вираз стає `console.log(false === false)`.
        -   `false` дорівнює `false`, тому виводиться `true`.

    3.  `console.log(Symbol('foo') === Symbol('foo'));`
        -   Перший `Symbol('foo')` створює новий унікальний символ.
        -   Другий `Symbol('foo')` створює **ще один** новий унікальний символ.
        -   Оскільки ці два символи є унікальними і не дорівнюють один одному, порівняння `===` повертає `false`.

4.  **Висновок:** `Number` та `Boolean`, викликані як функції, повертають примітиви, які порівнюються за значенням. `Symbol` завжди створює унікальне значення, тому два символи ніколи не будуть рівними один одному.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Примітивний тип `Symbol`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) | [JavaScript.info](https://javascript.info/symbol)
2.  **Функції-обгортки `Number` та `Boolean`:** [MDN (Number)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/Number) | [MDN (Boolean)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean/Boolean)
