### ПИТАННЯ 126. Що буде виведено?

```javascript
function getFine(speed, amount) {
  const formattedSpeed = new Intl.NumberFormat('en-US', {
    style: 'unit',
    unit: 'mile-per-hour'
  }).format(speed);

  const formattedAmount = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(amount);

  return `The driver drove ${formattedSpeed} and has to pay ${formattedAmount}`;
}

console.log(getFine(130, 300))
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
The driver drove 130 mph and has to pay $300.00
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Об'єкт `Intl.NumberFormat` є частиною API інтернаціоналізації в JavaScript (**Internationalization API**). Він дозволяє форматувати числа відповідно до мовних та регіональних стандартів.

2.  **Пояснення Концепції 2:** Перший виклик `new Intl.NumberFormat` використовує опції `{ style: 'unit', unit: 'mile-per-hour' }`. Це інструкція відформатувати число як одиницю виміру. Число `130` перетворюється на рядок `'130 mph'`, що відповідає стандарту `en-US`.

3.  **Пояснення Концепції 3:** Другий виклик використовує опції `{ style: 'currency', currency: 'USD' }`. Це форматує число як грошову одиницю. Число `300` перетворюється на рядок `'$300.00'`, додаючи знак долара та два знаки після коми.

4.  **Висновок:** Функція `getFine` створює два форматовані рядки: один для швидкості, інший для суми штрафу. Потім ці рядки підставляються у фінальний шаблонний рядок, що і призводить до кінцевого результату.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Intl.NumberFormat:** [Intl.NumberFormat - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat) | [Internationalization in JavaScript - Smashing Magazine](https://www.smashingmagazine.com/2020/07/javascript-internationalization-api/)
