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

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `Intl` API:** Для чого призначений об'єкт `Intl` в JavaScript?
2.  **Про Опцію `style: 'unit'`:** Що робить опція `style: 'unit'` в `Intl.NumberFormat`? Як вона змінить вигляд числа `130`?
3.  **Про Опцію `style: 'currency'`:** Що робить опція `style: 'currency'`? Які зміни вона внесе до числа `300`?
4.  **Про Метод `.format()`:** Що робить метод `.format()` об'єкта `Intl.NumberFormat`?