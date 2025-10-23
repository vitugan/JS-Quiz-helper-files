### ПИТАННЯ 1. Що буде виведено?

```javascript
function sayHi() {
  console.log(name);
  console.log(age);
  var name = 'Lydia';
  let age = 21;
}

sayHi();
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
undefined
ReferenceError
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Підняття змінних (**Hoisting**):** У JavaScript, оголошення змінних за допомогою `var` "піднімаються" (hoisted) на початок своєї області видимості (в даному випадку, функції `sayHi`). Однак, піднімається лише оголошення (`var name`), а не ініціалізація (`= 'Lydia'`). Тому, коли `console.log(name)` викликається, змінна `name` вже існує, але її значення ще не присвоєно і за замовчуванням дорівнює `undefined`.

2.  **Пояснення Концепції 2: Тимчасова мертва зона (**Temporal Dead Zone**):** Змінні, оголошені за допомогою `let` (і `const`), також піднімаються, але вони не ініціалізуються. Вони потрапляють у "тимчасову мертву зону" від початку блоку до місця їх фактичного оголошення. Спроба доступу до змінної `age` до її оголошення (`let age = 21;`) призводить до помилки `ReferenceError`.

3.  **Висновок:** Перший `console.log` виводить `undefined`, оскільки `name` піднято, але ще не ініціалізовано. Другий `console.log` спричиняє `ReferenceError`, тому що `age` знаходиться у тимчасовій мертвій зоні.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Підняття змінних у JavaScript (Hoisting):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Glossary/Hoisting) | [W3Schools](https://www.w3schools.com/js/js_hoisting.asp)
2.  **Тимчасова мертва зона (Temporal Dead Zone):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz) | [JavaScript.info](https://uk.javascript.info/variables#the-temporal-dead-zone)
