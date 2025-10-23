### ПИТАННЯ 62. Що буде виведено?

```javascript
const settings = {
  username: 'lydiahallie',
  level: 19,
  health: 90,
};

const data = JSON.stringify(settings, ['level', 'health']);
console.log(data);
```

- A: `"{\"level\":19, \"health\":90}"`
- B: `"{\"username\": \"lydiahallie\"}"`
- C: `"[\"level\", \"health\"]"`
- D: `"{\"username\": \"lydiahallie\", \"level\":19, \"health\":90}"`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{"level":19,"health":90}
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє роботу другого аргументу `JSON.stringify`.

1.  **Пояснення Концепції 1: `JSON.stringify()`:** Ця функція перетворює об'єкт JavaScript на рядок у форматі JSON (JavaScript Object Notation). За замовчуванням, вона включає всі перелічувані властивості об'єкта.

2.  **Пояснення Концепції 2: Аргумент `replacer`:** Функція `JSON.stringify()` може приймати другий аргумент, який називається `replacer`. Цей аргумент може бути функцією або масивом і дозволяє контролювати, які властивості потраплять у фінальний JSON-рядок.

3.  **Пояснення Концепції 3: `replacer` як масив:** Якщо `replacer` є масивом рядків, то в результуючий JSON-рядок будуть включені **тільки** ті властивості об'єкта, ключі яких присутні в цьому масиві. Всі інші властивості будуть проігноровані.

4.  **Аналіз коду:**
    1.  Ми викликаємо `JSON.stringify`, передаючи об'єкт `settings`.
    2.  Як другий аргумент (`replacer`) ми передаємо масив `['level', 'health']`.
    3.  `JSON.stringify` аналізує об'єкт `settings` і бачить, що потрібно включити лише властивості з ключами `level` та `health`.
    4.  Властивість `username` ігнорується, оскільки її ключа немає в масиві-фільтрі.
    5.  Функція створює JSON-рядок, що містить лише відфільтровані властивості.

5.  **Висновок:** `console.log(data)` виводить рядок `"{"level":19,"health":90}"`, оскільки масив `['level', 'health']` виступив у ролі "білого списку" для властивостей, які потрібно серіалізувати.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **`JSON.stringify()`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
2.  **Аргумент `replacer`:** [JavaScript.info (JSON.stringify)](https://javascript.info/json#json-stringify) (див. розділ про `replacer`)

```