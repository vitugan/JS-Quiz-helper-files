### ПИТАННЯ 129. Що буде виведено?

```javascript
const randomValue = 21;

function getInfo() {
  console.log(typeof randomValue);
  const randomValue = 'Lydia Hallie';
}

getInfo();
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
ReferenceError: Cannot access 'randomValue' before initialization
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** У JavaScript змінні, оголошені за допомогою `let` та `const`, "піднімаються" (**Hoisting**), але не ініціалізуються. Це означає, що рушій знає про їх існування в межах їхньої області видимості, але вони не доступні до моменту їх фактичного оголошення в коді.

2.  **Пояснення Концепції 2:** Проміжок коду від початку області видимості до рядка, де змінна `let` або `const` оголошена, називається "Тимчасовою мертвою зоною" (**Temporal Dead Zone, TDZ**). Будь-яка спроба доступу до змінної в її TDZ призводить до `ReferenceError`.

3.  **Висновок:** Усередині функції `getInfo` існує своя власна змінна `randomValue`, оголошена через `const`. Коли виконується `console.log(typeof randomValue)`, рушій намагається отримати доступ до *локальної* змінної `randomValue`. Однак на цей момент локальна змінна ще не була ініціалізована — вона знаходиться у своїй тимчасовій мертвій зоні. Тому виникає `ReferenceError`. Рушій не шукає глобальну змінну `randomValue`, оскільки в поточній області видимості вже існує (хоч і неініціалізована) змінна з таким самим ім'ям.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Тимчасова мертва зона (TDZ):** [Temporal Dead Zone (TDZ) Demystified](https://www.freecodecamp.org/news/what-is-the-temporal-dead-zone-and-why-does-it-exist/) | [Temporal Dead Zone (TDZ) in JavaScript](https://www.geeksforgeeks.org/temporal-dead-zone-tdz-in-javascript/)
2.  **Підняття (Hoisting):** [Hoisting - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting) | [JavaScript Hoisting Explained with Examples](https://www.javascripttutorial.net/javascript-hoisting/)
