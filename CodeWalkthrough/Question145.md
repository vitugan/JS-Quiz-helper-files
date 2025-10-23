### ПИТАННЯ 145. Що буде виведено?

```javascript
let count = 0;
const nums = [0, 1, 2, 3];

nums.forEach(num => {
	if (num) count += 1
})

console.log(count)
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
3
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Метод `forEach`.** Метод `forEach` виконує надану функцію один раз для кожного елемента в масиві. У нашому випадку, він проходить по кожному числу в масиві `nums`.

2.  **Пояснення Концепції 2: "Правдиві" (Truthy) та "Хибні" (Falsy) значення.** В умові `if (num)` JavaScript неявно перетворює `num` на булеве значення.
    *   Значення, які перетворюються на `false`, називаються "хибними" (falsy). До них належать `0`, `""`, `null`, `undefined`, `NaN` та `false`.
    *   Всі інші значення, включаючи будь-які ненульові числа, є "правдивими" (truthy).

3.  **Аналіз ітерацій:**
    *   **`num = 0`:** `if(0)` є `false`. Блок `if` не виконується. `count` залишається `0`.
    *   **`num = 1`:** `if(1)` є `true`. `count` збільшується до `1`.
    *   **`num = 2`:** `if(2)` є `true`. `count` збільшується до `2`.
    *   **`num = 3`:** `if(3)` є `true`. `count` збільшується до `3`.

4.  **Висновок:** Цикл проходить чотири рази, але умова `if (num)` є істинною лише для трьох елементів (`1`, `2`, `3`). Тому лічильник `count` збільшується тричі, і його фінальне значення дорівнює `3`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Array.prototype.forEach():** [Array.prototype.forEach() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) | [JavaScript Array forEach() - w3schools](https://www.w3schools.com/jsref/jsref_foreach.asp)
2.  **Truthy та Falsy:** [Truthy - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) | [Falsy - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)
