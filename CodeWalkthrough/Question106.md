### ПИТАННЯ 106. Що буде виведено?

```javascript
const colorConfig = {
  red: true,
  blue: false,
  green: true,
  black: true,
  yellow: false,
};

const colors = ['pink', 'red', 'blue'];

console.log(colorConfig.colors[1]);
```

- A: `true`
- B: `false`
- C: `undefined`
- D: `TypeError`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
TypeError: Cannot read properties of undefined (reading '1')
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє різницю між доступом до властивостей через крапку та дужки.

1.  **Пояснення Концепції 1: Доступ до властивостей через крапку (`.`):** Коли ви використовуєте крапкову нотацію (наприклад, `object.property`), JavaScript шукає в об'єкті властивість з **буквальним ім'ям** `property`.

2.  **Аналіз коду крок за кроком:**
    1.  Розглянемо вираз `colorConfig.colors[1]`.
    2.  Спочатку виконується `colorConfig.colors`. JavaScript намагається знайти властивість з ключем `"colors"` в об'єкті `colorConfig`.
    3.  В об'єкті `colorConfig` немає властивості з таким ключем. Є `red`, `blue` і т.д., але не `colors`.
    4.  Спроба доступу до неіснуючої властивості повертає `undefined`.
    5.  Тепер вираз виглядає як `undefined[1]`.
    6.  Ми намагаємося отримати доступ до властивості з індексом `1` у значення `undefined`.

3.  **Висновок:** Оскільки `undefined` не є об'єктом і не має жодних властивостей, спроба отримати доступ до будь-якої властивості на ньому призводить до помилки `TypeError`.

    **Як отримати бажаний результат?**
    Якби ми хотіли динамічно використати значення з масиву `colors` як ключ, потрібно було б використовувати дужкову нотацію:
    ```javascript
    // colors[1] обчислюється в "red"
    // вираз стає colorConfig["red"]
    console.log(colorConfig[colors[1]]); // Вивело б: false (бо colors[1] це 'red', а не 'blue')
    // Щоб отримати false, треба було б colorConfig[colors[2]]
    ```

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Доступ до властивостей об'єктів:** [MDN Web Docs (Property accessors)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors)
2.  **`TypeError`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError)
