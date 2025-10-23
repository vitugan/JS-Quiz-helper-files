### ПИТАННЯ 155. Що буде виведено?

```javascript
let randomValue = { name: "Lydia" }
randomValue = 23

if (!typeof randomValue === "string") {
	console.log("It's not a string!")
} else {
	console.log("Yay it's a string!")
}
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Yay it's a string!
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Пріоритет операторів.** У JavaScript оператор `typeof` має вищий пріоритет, ніж логічне "НЕ" (`!`). Це означає, що спочатку буде обчислено `typeof randomValue`, і тільки потім до результату буде застосовано `!`.

2.  **Аналіз умови `if`:**
    1.  Спочатку змінній `randomValue` присвоюється об'єкт, а потім її значення перезаписується числом `23`.
    2.  Обчислюється `typeof randomValue`. Оскільки `randomValue` дорівнює `23`, `typeof` повертає рядок `"number"`.
    3.  Тепер вираз виглядає так: `if (!"number" === "string")`.
    4.  Застосовується оператор `!`. Будь-який непустий рядок, включаючи `"number"`, є "правдивим" (truthy) значенням. `!true` дорівнює `false`.
    5.  Тепер вираз виглядає так: `if (false === "string")`.
    6.  Оператор суворої рівності `===` перевіряє значення та тип. `false` (булевий тип) не дорівнює `"string"` (рядковий тип). Умова повертає `false`.

3.  **Висновок:** Оскільки умова в `if` є хибною, виконується блок `else`, і в консоль виводиться `"Yay it's a string!"`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Пріоритет операторів:** [Operator precedence - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence)
2.  **Оператор `typeof`:** [typeof - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
