### ПИТАННЯ 137. Which of the following will modify the `person` object?

```javascript
const person = {
  name: 'Lydia Hallie',
  address: {
    street: '100 Main St',
  },
};

Object.freeze(person);
```

- A: `person.name = "Evan Bacon"`
- B: `delete person.address`
- C: `person.address.street = "101 Main St"`
- D: `person.pet = { name: "Mara" }`

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь:

```
// C: person.address.street = "101 Main St"
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Метод `Object.freeze()` "заморожує" об'єкт. Це означає, що не можна додавати, видаляти або змінювати *прямі* властивості цього об'єкта.

2.  **Пояснення Концепції 2:** `Object.freeze()` виконує *поверхневе* заморожування (**Shallow Freeze**). Це означає, що заморожуються лише властивості самого об'єкта `person`. Якщо одна з властивостей є іншим об'єктом (як `person.address`), то цей вкладений об'єкт *не* заморожується.

3.  **Аналіз варіантів:**
    *   **A: `person.name = "Evan Bacon"`:** Спроба змінити пряму властивість замороженого об'єкта. Це не спрацює.
    *   **B: `delete person.address`:** Спроба видалити пряму властивість замороженого об'єкта. Це не спрацює.
    *   **C: `person.address.street = "101 Main St"`:** Ми звертаємося до об'єкта `person.address`. Цей об'єкт не був заморожений. Тому ми можемо успішно змінити його властивість `street`.
    *   **D: `person.pet = { name: "Mara" }`:** Спроба додати нову властивість до замороженого об'єкта `person`. Це не спрацює.

4.  **Висновок:** Єдина успішна операція — це зміна властивості вкладеного об'єкта, оскільки `Object.freeze()` не діє рекурсивно.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Object.freeze():** [Object.freeze() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) | [How to Deep Freeze a JavaScript Object - freeCodeCamp](https://www.freecodecamp.org/news/how-to-deep-freeze-a-javascript-object/)
