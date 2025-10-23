### ПИТАННЯ 76. Що буде виведено?

```javascript
const { firstName: myName } = { firstName: 'Lydia' };

console.log(firstName);
```

- A: `"Lydia"`
- B: `"myName"`
- C: `undefined`
- D: `ReferenceError`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
ReferenceError: firstName is not defined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє деструктуризацію об'єктів з перейменуванням.

1.  **Пояснення Концепції 1: Деструктуризація об'єктів:** Цей синтаксис дозволяє "розпаковувати" властивості з об'єктів у змінні. Базовий синтаксис виглядає так: `const { propertyName } = object;`, що створює змінну `propertyName` зі значенням `object.propertyName`.

2.  **Пояснення Концепції 2: Деструктуризація з перейменуванням:** JavaScript дозволяє не тільки витягти властивість, але й одразу присвоїти її значення змінній з іншим ім'ям. Синтаксис для цього: `const { sourceProperty: newName } = object;`.
    -   `sourceProperty` — це ключ, який ми шукаємо в об'єкті.
    -   `newName` — це ім'я нової змінної, в яку буде збережено значення.

3.  **Аналіз коду:**
    1.  `const { firstName: myName } = { firstName: 'Lydia' };` — ми використовуємо деструктуризацію з перейменуванням.
    2.  JavaScript шукає властивість `firstName` в об'єкті `{ firstName: 'Lydia' }`. Він знаходить її, і її значення — `'Lydia'`.
    3.  Це значення присвоюється новій змінній, ім'я якої вказано після двокрапки, тобто `myName`.
    4.  В результаті цієї операції створюється **лише одна** змінна: `myName`, яка дорівнює `'Lydia'`.
    5.  Змінна з ім'ям `firstName` **не створюється**.

4.  **Висновок:** Коли `console.log(firstName)` намагається виконатися, рушій JavaScript не може знайти жодної змінної з ім'ям `firstName` у поточній області видимості. Це призводить до помилки `ReferenceError`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Деструктуризація об'єктів:** [MDN Web Docs (Destructuring assignment)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#object_destructuring)
2.  **Перейменування при деструктуризації:** [JavaScript.info (Destructuring assignment)](https://javascript.info/destructuring-assignment#renaming-the-colon)
