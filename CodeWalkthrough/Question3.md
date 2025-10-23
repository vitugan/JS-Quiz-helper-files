### ПИТАННЯ 3. Що буде виведено?

```javascript
const shape = {
  radius: 10,
  diameter() {
    return this.radius * 2;
  },
  perimeter: () => 2 * Math.PI * this.radius,
};

console.log(shape.diameter());
console.log(shape.perimeter());
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
20
NaN
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: `this` у звичайних функціях (**Regular Functions**):** Метод `diameter` є звичайною функцією, оголошеною в об'єкті. Коли ми викликаємо `shape.diameter()`, ключове слово `this` всередині цієї функції посилається на об'єкт, з якого вона була викликана, тобто на `shape`. Тому `this.radius` коректно отримує значення `10` з об'єкта `shape`, і функція повертає `10 * 2`, що дорівнює `20`.

2.  **Пояснення Концепції 2: `this` у стрілкових функціях (**Arrow Functions**):** Метод `perimeter` є стрілковою функцією. На відміну від звичайних функцій, стрілкові функції не мають свого власного контексту `this`. Вони успадковують `this` з оточуючого їх лексичного контексту. У цьому випадку, `perimeter` визначено в глобальному контексті (або в контексті модуля), де `this` не посилається на об'єкт `shape`. Оскільки в глобальному контексті немає властивості `radius`, `this.radius` повертає `undefined`. Будь-яка математична операція з `undefined` (наприклад, `2 * Math.PI * undefined`) призводить до результату `NaN` (Not-a-Number).

3.  **Висновок:** `diameter()` працює очікувано, оскільки `this` посилається на об'єкт `shape`. `perimeter()` повертає `NaN`, тому що `this` у стрілковій функції не посилається на `shape`, а успадковується з глобального контексту, де `radius` не визначено.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Ключове слово `this` в JavaScript:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) | [JavaScript.info](https://uk.javascript.info/object-methods)
2.  **Стрілкові функції (Arrow Functions):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) | [W3Schools](https://www.w3schools.com/js/js_arrow_function.asp)
