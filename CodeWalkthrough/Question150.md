### ПИТАННЯ 150. Що буде виведено?

```javascript
const animals = {};
let dog = { emoji: '🐶' }
let cat = { emoji: '🐈' }

animals[dog] = { ...dog, name: "Mara" }
animals[cat] = { ...cat, name: "Sara" }

console.log(animals[dog])
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{ emoji: "🐈", name: "Sara" }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Ключі об'єктів — це рядки.** У JavaScript ключі об'єктів завжди є рядками (або символами). Якщо ви намагаєтеся використати інший тип даних як ключ, JavaScript неявно перетворить його на рядок.

2.  **Пояснення Концепції 2: Перетворення об'єкта на рядок.** Коли звичайний об'єкт використовується в контексті, де очікується рядок (наприклад, як ключ іншого об'єкта), він перетворюється за допомогою свого методу `toString()`. За замовчуванням, `({}).toString()` повертає рядок `"[object Object]"`.

3.  **Аналіз виконання:**
    *   `animals[dog] = ...`: Об'єкт `dog` використовується як ключ. Він перетворюється на рядок `"[object Object]"`. Отже, ми встановлюємо `animals["[object Object]"] = { emoji: "🐶", name: "Mara" }`.
    *   `animals[cat] = ...`: Об'єкт `cat` також використовується як ключ. Він *також* перетворюється на той самий рядок `"[object Object]"`. Отже, ми *перезаписуємо* попереднє значення. Тепер `animals["[object Object]"]` дорівнює `{ emoji: "🐈", name: "Sara" }`.
    *   `console.log(animals[dog])`: Ми знову намагаємося отримати значення за ключем `dog`. `dog` знову перетворюється на `"[object Object]"`. Ми отримуємо останнє значення, записане за цим ключем, а саме об'єкт кота.

4.  **Висновок:** Оскільки обидва об'єкти `dog` і `cat` при перетворенні на ключ дають однаковий рядок `"[object Object]"`, вони посилаються на одну і ту ж властивість в об'єкті `animals`. Друге присвоєння перезаписує перше.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Ключі об'єктів:** [Working with objects - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects#object_keys_and_property_names)
2.  **Object.prototype.toString():** [Object.prototype.toString() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString)
