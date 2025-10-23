### ПИТАННЯ 120. Що буде виведено?

```javascript
const groceries = ['banana', 'apple', 'peanuts'];

if (groceries.indexOf('banana')) {
  console.log('We have to buy bananas!');
} else {
  console.log(`We don't have to buy bananas!`);
}
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
We don't have to buy bananas!
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Метод `indexOf()` повертає перший індекс, за яким даний елемент може бути знайдений в масиві, або `-1`, якщо елемент не знайдено. У нашому випадку, `groceries.indexOf('banana')` повертає `0`, оскільки 'banana' є першим елементом масиву (з індексом 0).

2.  **Пояснення Концепції 2:** У JavaScript існують "правдиві" (**truthy**) та "хибні" (**falsy**) значення. Коли значення використовується в логічному контексті, наприклад, в умові `if`, воно перетворюється на `true` або `false`. Число `0` є одним з небагатьох "хибних" (falsy) значень у JavaScript. Інші включають `false`, `null`, `undefined`, `NaN` та порожній рядок `""`.

3.  **Висновок:** Умова `if (groceries.indexOf('banana'))` перетворюється на `if (0)`. Оскільки `0` є хибним (falsy) значенням, умова `if` не виконується, і натомість виконується блок `else`. Тому в консоль виводиться рядок "We don't have to buy bananas!".

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Array.prototype.indexOf():** [Array.prototype.indexOf() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) | [JavaScript Array indexOf() Method](https://www.w3schools.com/jsref/jsref_indexof_array.asp)
2.  **Truthy та Falsy:** [Truthy - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) | [Falsy - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)
