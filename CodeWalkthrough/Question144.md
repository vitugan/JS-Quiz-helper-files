### ПИТАННЯ 144. What do we need to add to the `person` object to get `["Lydia Hallie", 21]` as the output of `[...person]`?

```javascript
const person = {
  name: "Lydia Hallie",
  age: 21,
  *[Symbol.iterator]() { yield* Object.values(this) }
}

// [...person] // ["Lydia Hallie", 21]
```

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь:

```
// C: *[Symbol.iterator]() { yield* Object.values(this) }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Ітерабельність та Spread-синтаксис.** Оператор розповсюдження (`...`) працює тільки з *ітерабельними* об'єктами (такими як масиви, рядки, `Map`, `Set`). Звичайні об'єкти `{}` за замовчуванням не є ітерабельними.

2.  **Пояснення Концепції 2: Протокол ітерації.** Щоб зробити об'єкт ітерабельним, він повинен реалізувати метод з ключем `[Symbol.iterator]`. Цей метод має повертати об'єкт-ітератор (який має метод `next()`).

3.  **Пояснення Концепції 3: Генератори як прості ітератори.** Функції-генератори (`function*`) є простим способом створення ітераторів. Коли ви викликаєте генератор, він повертає об'єкт-ітератор. Ключове слово `yield` повертає наступне значення в послідовності.

4.  **Аналіз рішення:**
    *   Нам потрібно, щоб `[...person]` повернув масив значень об'єкта.
    *   Ми додаємо до об'єкта `person` метод-генератор `*[Symbol.iterator]()`.
    *   `Object.values(this)` повертає масив значень об'єкта `person`: `["Lydia Hallie", 21]`.
    *   Оператор `yield*` делегує ітерацію іншому ітерабельному об'єкту. У цьому випадку він проходить по масиву `["Lydia Hallie", 21]` і `yield`-ить кожне його значення по черзі.
    *   Таким чином, `[...person]` успішно збирає ці значення в новий масив.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Протоколи ітерації:** [Iteration protocols - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) | [Iterables - javascript.info](https://javascript.info/iterable)
2.  **Symbol.iterator:** [Symbol.iterator - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
