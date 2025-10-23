### ПИТАННЯ 95. Що буде виведено?

```javascript
function nums(a, b) {
  if (a > b) console.log('a is bigger');
  else console.log('b is bigger');
  return
  a + b;
}

console.log(nums(4, 2));
console.log(nums(1, 2));
```

- A: `a is bigger`, `6` and `b is bigger`, `3`
- B: `a is bigger`, `undefined` and `b is bigger`, `undefined`
- C: `undefined` and `undefined`
- D: `SyntaxError`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
a is bigger
undefined
b is bigger
undefined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє роботу механізму автоматичної вставки крапки з комою (ASI).

1.  **Пояснення Концепції 1: Автоматична вставка крапки з комою (**Automatic Semicolon Insertion - ASI**):** Хоча в JavaScript крапки з комою (`;`) на кінцях рядків часто є необов'язковими, рушій JavaScript автоматично вставляє їх за певними правилами, щоб завершити інструкції. Одне з ключових правил: якщо рушій зустрічає кінець рядка, а наступний токен не може бути оброблений як продовження поточного рядка, він вставляє крапку з комою. Особливо це стосується таких ключових слів, як `return`, `break`, `continue`, `throw`.

2.  **Аналіз коду функції `nums`:**
    -   Через механізм ASI, код всередині функції інтерпретується так, ніби він написаний наступним чином:
        ```javascript
        function nums(a, b) {
          if (a > b) console.log('a is bigger');
          else console.log('b is bigger');
          return; // <--- ASI вставляє крапку з комою тут!
          a + b;   // Цей рядок стає недосяжним кодом.
        }
        ```
    -   Оператор `return;` без значення змушує функцію негайно завершити роботу і повернути `undefined`.
    -   Рядок `a + b;` ніколи не виконується, оскільки він стоїть після `return`.

3.  **Аналіз викликів:**
    -   `console.log(nums(4, 2));`
        1.  Викликається `nums(4, 2)`.
        2.  `4 > 2` є `true`, тому виводиться `a is bigger`.
        3.  Функція повертає `undefined`.
        4.  `console.log` виводить `undefined`.
    -   `console.log(nums(1, 2));`
        1.  Викликається `nums(1, 2)`.
        2.  `1 > 2` є `false`, тому виводиться `b is bigger`.
        3.  Функція повертає `undefined`.
        4.  `console.log` виводить `undefined`.

4.  **Висновок:** Через автоматичну вставку крапки з комою після `return`, функція завжди повертає `undefined`, а вираз `a + b` ніколи не обчислюється.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Автоматична вставка крапки з комою (ASI):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion) | [JavaScript.info (Semicolons)](https://javascript.info/structure#semicolons)
2.  **Оператор `return`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/return)
