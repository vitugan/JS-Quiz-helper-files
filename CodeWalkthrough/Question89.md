### ПИТАННЯ 89. Що буде виведено?

```javascript
// module.js
export default () => 'Hello world';
export const name = 'Lydia';

// index.js
import * as data from './module';

console.log(data);
```

- A: `{ default: function default(), name: "Lydia" }`
- B: `{ default: function default() }`
- C: `{ default: "Hello world", name: "Lydia" }`
- D: Глобальний об'єкт `module.js`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде (може дещо відрізнятися в різних середовищах):

```
[Module: null prototype] { default: [Function: default], name: 'Lydia' }
```
Або просто:
```
{ default: () => 'Hello world', name: 'Lydia' }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє імпорт простору імен з ES-модуля.

1.  **Пояснення Концепції 1: Типи експортів:** В ES-модулях існують два основні типи експорту:
    -   **Іменований експорт (`export const ...`):** Дозволяє експортувати кілька значень з одного файлу. При імпорті їх потрібно вказувати за іменем у фігурних дужках: `import { name } from ...`.
    -   **Експорт за замовчуванням (`export default ...`):** Дозволяє експортувати одне головне значення з файлу. При імпорті йому можна дати будь-яке ім'я: `import myFunc from ...`.

2.  **Пояснення Концепції 2: Імпорт простору імен (`import * as ...`):** Синтаксис `import * as <name> from 'module'` імпортує **все**, що експортується з модуля, і об'єднує це в один об'єкт, який називається "простір імен модуля" (module namespace object).

3.  **Аналіз коду:**
    1.  Файл `module.js` має два експорти:
        -   Один експорт за замовчуванням (безіменна функція).
        -   Один іменований експорт (константа `name`).
    2.  `import * as data from './module';` — ми імпортуємо всі експорти з `module.js` в один об'єкт під назвою `data`.
    3.  Цей об'єкт `data` буде мати таку структуру:
        -   Властивість `default` буде містити значення, експортоване за замовчуванням. У нашому випадку, це функція `() => 'Hello world'`.
        -   Кожен іменований експорт стане окремою властивістю цього об'єкта. У нашому випадку, властивість `name` отримає значення константи `name`, тобто `'Lydia'`.

4.  **Висновок:** `console.log(data)` виводить об'єкт, який представляє всі експорти з `module.js`. Він містить властивість `default` для експорту за замовчуванням і властивість `name` для іменованого експорту.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **ES-модулі:** [JavaScript.info (Modules)](https://javascript.info/modules)
2.  **`import`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
3.  **`export`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
