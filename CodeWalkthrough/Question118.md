### ПИТАННЯ 118. Що буде виведено?

```javascript
let num = 1;
const list = ['🥳', '🤠', '🥰', '🤪'];

console.log(list[(num += 1)]);
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
🥰
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Оператор додавання з присвоєнням (`+=`) (**Addition assignment**) спочатку додає праве значення до лівого, а потім присвоює результат лівій змінній. У нашому випадку `num += 1` є скороченням для `num = num + 1`. Початкове значення `num` - `1`, тому вираз `(num += 1)` обчислюється як `1 + 1`, що дорівнює `2`. Нове значення `num` стає `2`.

2.  **Пояснення Концепції 2:** При доступі до елементів масиву за допомогою дужкової нотації (`[]`) (**Property accessors**), вираз усередині дужок обчислюється першим. Це обчислене значення потім використовується як індекс для доступу до елемента масиву.

3.  **Висновок:** Спочатку обчислюється вираз `(num += 1)`, що дає результат `2`. Потім цей результат використовується як індекс для доступу до масиву `list`. Елемент з індексом `2` в масиві `list` — це емодзі `🥰`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Оператори присвоєння:** [Assignment Operators - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Assignment_Operators) | [JavaScript Assignment Operators](https://www.w3schools.com/js/js_assignment.asp)
2.  **Доступ до масивів:** [Accessing array elements - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#accessing_array_elements) | [JavaScript Array](https://www.javascripttutorial.net/javascript-array/)