### ПИТАННЯ 74. Що буде виведено?

```javascript
function addToList(item, list) {
  return list.push(item);
}

const result = addToList('apple', ['banana']);
console.log(result);
```

- A: `['apple', 'banana']`
- B: `2`
- C: `true`
- D: `undefined`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
2
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє, яке значення повертає метод `push`.

1.  **Пояснення Концепції 1: Метод `Array.prototype.push()`:** Метод `push()` додає один або більше елементів у кінець масиву. Це метод, який **модифікує (мутує)** оригінальний масив.

2.  **Пояснення Концепції 2: Значення, що повертає `push()`:** Багато хто помилково вважає, що `push()` повертає змінений масив. Насправді, згідно зі специфікацією, метод `push()` повертає **нову довжину масиву** після додавання елементів.

3.  **Аналіз коду крок за кроком:**
    1.  Викликається функція `addToList('apple', ['banana'])`.
    2.  Всередині функції виконується `list.push(item)`. Це еквівалентно `['banana'].push('apple')`.
    3.  Елемент `'apple'` додається в кінець масиву. Тепер масив виглядає так: `['banana', 'apple']`.
    4.  Метод `push()` повертає нову довжину масиву, яка дорівнює `2`.
    5.  Це значення (`2`) повертається з функції `addToList`.
    6.  Змінній `result` присвоюється значення `2`.

4.  **Висновок:** `console.log(result)` виводить в консоль значення `2`, оскільки це саме те, що повернув метод `push()`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **`Array.prototype.push()`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
2.  **Мутація масивів:** [freeCodeCamp (Array Mutation in JavaScript)](https://www.freecodecamp.org/news/array-mutation-in-javascript/)
