### ПИТАННЯ 134. How can we invoke `sum` in `sum.js` from `index.js?`

```javascript
// sum.js
export default function sum(x) {
  return x + x;
}

// index.js
import * as sum from './sum';
```

- A: `sum(4)`
- B: `sum.sum(4)`
- C: `sum.default(4)`
- D: Default aren't imported with `*`, only named exports

-----

## 🇺🇦 Фактичний Вивід

Правильний спосіб виклику:

```
// C: sum.default(4)
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Модулі ES6 (`import`/`export`).** JavaScript дозволяє розділяти код на файли-модулі. `export` робить функції або змінні доступними для інших файлів, а `import` дозволяє їх використовувати.

2.  **Пояснення Концепції 2: `export default` vs. `export`.**
    *   `export` (іменований експорт) дозволяє експортувати кілька значень з одного файлу.
    *   `export default` (експорт за замовчуванням) дозволяє експортувати одне основне значення з файлу.

3.  **Пояснення Концепції 3: Імпорт простору імен (`import * as ...`).** Синтаксис `import * as sum from './sum'` імпортує *все*, що експортується з файлу `./sum.js`, і об'єднує це в один об'єкт під назвою `sum`.
    *   Іменовані експорти стають властивостями цього об'єкта.
    *   Експорт за замовчуванням (`export default`) стає спеціальною властивістю з ім'ям `default`.

4.  **Висновок:** Оскільки ми використали `import * as sum`, змінна `sum` в `index.js` є об'єктом, що виглядає так: `{ default: function sum(x) { ... } }`. Щоб отримати доступ до функції, експортованої за замовчуванням, нам потрібно звернутися до властивості `default` цього об'єкта. Тому правильний виклик — `sum.default(4)`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Модулі в JavaScript:** [JavaScript modules - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) | [Modules, introduction - javascript.info](https://javascript.info/modules)
