### ПИТАННЯ 122. Що буде виведено?

```javascript
const name = 'Lydia Hallie';

console.log(!typeof name === 'object');
console.log(!typeof name === 'string');
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
false
false
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Пріоритет операторів (**Operator Precedence**) визначає порядок, у якому виконуються операції. У JavaScript оператор `typeof` має вищий пріоритет, ніж логічне "НЕ" (`!`). Тому спочатку виконується `typeof name`.

2.  **Пояснення Концепції 2:** Оператор `typeof` завжди повертає рядок, що описує тип операнда. У нашому випадку `typeof name` повертає рядок `'string'`, оскільки `name` є рядком.

3.  **Пояснення Концепції 3:** Логічний оператор "НЕ" (`!`) перетворює значення на булеве і інвертує його. Будь-який непустий рядок (включаючи `'string'`) є "правдивим" (truthy) значенням. Отже, `!'string'` обчислюється як `!true`, що дорівнює `false`.

4.  **Висновок:** Обидва вирази зводяться до порівняння `false` з рядком за допомогою оператора суворої рівності (`===`).
    *   `false === 'object'` повертає `false`, оскільки булеве значення не дорівнює рядку.
    *   `false === 'string'` також повертає `false` з тієї ж причини.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Пріоритет операторів:** [Operator precedence - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence) | [JavaScript Operator Precedence](https://www.w3schools.com/js/js_precedence.asp)
2.  **Оператор `typeof`:** [typeof - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof) | [JavaScript typeof Operator](https://www.w3schools.com/jsref/jsref_typeof.asp)
