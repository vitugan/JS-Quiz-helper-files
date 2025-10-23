### ПИТАННЯ 128. Що буде виведено?

```javascript
const name = 'Lydia Hallie';
const age = 21;

console.log(Number.isNaN(name));
console.log(Number.isNaN(age));

console.log(isNaN(name));
console.log(isNaN(age));
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
false
false
true
false
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Метод `Number.isNaN()` — це строгий спосіб перевірки. Він повертає `true` тільки в тому випадку, якщо значення, яке ви передаєте, має тип `Number` і є `NaN` (**Not-a-Number**). Він *не* намагається перетворити аргумент на число.
    *   `Number.isNaN(name)`: `name` — це рядок, а не число. Тому повертається `false`.
    *   `Number.isNaN(age)`: `age` — це число, але це `21`, а не `NaN`. Тому повертається `false`.

2.  **Пояснення Концепції 2:** Глобальна функція `isNaN()` працює інакше. Перш ніж перевіряти, вона намагається перетворити переданий аргумент на число. Якщо перетворення не вдається і результатом є `NaN`, вона повертає `true`.
    *   `isNaN(name)`: `isNaN('Lydia Hallie')`. JavaScript намагається перетворити `'Lydia Hallie'` на число. Це не вдається, результатом є `NaN`. Тому `isNaN` повертає `true`.
    *   `isNaN(age)`: `isNaN(21)`. `21` вже є числом, і це не `NaN`. Тому `isNaN` повертає `false`.

3.  **Висновок:** Ключова різниця полягає в перетворенні типів. `Number.isNaN()` є більш передбачуваним і перевіряє тільки фактичне значення `NaN`, тоді як глобальна `isNaN()` перевіряє, чи може значення бути перетворене на `NaN`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Різниця між `isNaN` та `Number.isNaN`:** [isNaN() vs Number.isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN#description) | [What's the difference between isNaN() and Number.isNaN() in JavaScript?](https://stackoverflow.com/questions/29255843/whats-the-difference-between-isnan-and-number-isnan-in-javascript)
