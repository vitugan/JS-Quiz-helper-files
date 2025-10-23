### ПИТАННЯ 61. Що буде виведено?

```javascript
const person = { name: 'Lydia' };

Object.defineProperty(person, 'age', { value: 21 });

console.log(person);
console.log(Object.keys(person));
```

- A: `{ name: "Lydia", age: 21 }`, `["name", "age"]`
- B: `{ name: "Lydia", age: 21 }`, `["name"]`
- C: `{ name: "Lydia"}`, `["name", "age"]`
- D: `{ name: "Lydia"}`, `["age"]`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{ name: 'Lydia', age: 21 }
[ 'name' ]
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє роботу `Object.defineProperty` та дескрипторів властивостей.

1.  **Пояснення Концепції 1: `Object.defineProperty()`:** Цей метод дозволяє точно додавати або змінювати властивість на об'єкті. Він дає набагато більше контролю, ніж просте присвоєння, дозволяючи налаштовувати так звані "дескриптори властивості".

2.  **Пояснення Концепції 2: Дескриптори властивостей та `enumerable`:** Кожна властивість об'єкта має набір атрибутів (дескрипторів). Один з найважливіших — це `enumerable`. 
    -   Якщо `enumerable: true`, властивість буде з'являтися в циклах `for...in` та в результаті `Object.keys()`.
    -   Якщо `enumerable: false`, властивість буде "прихованою" для цих операцій, хоча вона все ще існує і доступна напряму.
    -   **Важливо:** Коли ви додаєте властивість за допомогою `Object.defineProperty`, всі булеві дескриптори (`enumerable`, `writable`, `configurable`) за замовчуванням мають значення `false`.

3.  **Аналіз коду:**
    1.  `const person = { name: 'Lydia' };` — створюється об'єкт. Властивість `name`, створена таким чином, за замовчуванням є перелічуваною (`enumerable: true`).
    2.  `Object.defineProperty(person, 'age', { value: 21 });` — до об'єкта `person` додається нова властивість `age`. Оскільки ми не вказали дескриптори, вони отримують значення за замовчуванням, включаючи `enumerable: false`.
    3.  `console.log(person);` — виводить сам об'єкт. Більшість сучасних консолей показують усі властивості об'єкта, навіть неперелічувані. Тому ми бачимо `{ name: 'Lydia', age: 21 }`.
    4.  `console.log(Object.keys(person));` — метод `Object.keys()` повертає масив, що містить лише **перелічувані (enumerable)** ключі об'єкта. Оскільки `name` є перелічуваною, а `age` — ні, `Object.keys()` повертає масив, що містить лише `['name']`.

4.  **Висновок:** Властивість `age` була успішно додана до об'єкта, але оскільки вона не є перелічуваною, `Object.keys()` її ігнорує.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **`Object.defineProperty()`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
2.  **Дескриптори властивостей:** [JavaScript.info](https://javascript.info/property-descriptors)
3.  **Перелічуваність властивостей:** [MDN Web Docs (Enumerability and ownership of properties)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties)
