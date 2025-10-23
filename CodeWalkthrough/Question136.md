### ПИТАННЯ 136. Which of the following will modify the `person` object?

```javascript
const person = { name: 'Lydia Hallie' };

Object.seal(person);
```

- A: `person.name = "Evan Bacon"`
- B: `person.age = 21`
- C: `delete person.name`
- D: `Object.assign(person, { age: 21 })`

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь:

```
// A: person.name = "Evan Bacon"
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Метод `Object.seal()` "запечатує" об'єкт. Це означає, що ви більше не можете додавати до нього нові властивості або видаляти існуючі. Всі існуючі властивості стають неконфігурованими.

2.  **Пояснення Концепції 2:** Важливою особливістю `Object.seal()` є те, що він *дозволяє* змінювати значення існуючих властивостей, якщо вони були доступними для запису (`writable: true`) до запечатування.

3.  **Аналіз варіантів:**
    *   **A: `person.name = "Evan Bacon"`:** Це зміна значення існуючої властивості `name`. Оскільки `Object.seal()` це дозволяє, ця операція успішно змінить об'єкт.
    *   **B: `person.age = 21`:** Це спроба додати нову властивість `age`. `Object.seal()` забороняє це.
    *   **C: `delete person.name`:** Це спроба видалити існуючу властивість. `Object.seal()` забороняє це.
    *   **D: `Object.assign(person, { age: 21 })`:** Це ще один спосіб додати нову властивість `age`. `Object.seal()` забороняє це.

4.  **Висновок:** Єдина дозволена операція над запечатаним об'єктом з цього списку — це зміна значення існуючої властивості.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Object.seal():** [Object.seal() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/seal) | [JavaScript Object.seal() method - GeeksforGeeks](https://www.geeksforgeeks.org/javascript-object-seal-method/)
