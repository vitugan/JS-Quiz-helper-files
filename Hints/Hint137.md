### ПИТАННЯ 137. Which of the following will modify the `person` object?

```javascript
const person = {
  name: 'Lydia Hallie',
  address: {
    street: '100 Main St',
  },
};

Object.freeze(person);
```

- A: `person.name = "Evan Bacon"`
- B: `delete person.address`
- C: `person.address.street = "101 Main St"`
- D: `person.pet = { name: "Mara" }`

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `Object.freeze()`:** Що саме забороняє робити `Object.freeze()` з об'єктом?
2.  **Про Глибину Заморозки:** Чи є `Object.freeze()` "глибокою" операцією? Іншими словами, чи заморожує він також і вкладені об'єкти?
3.  **Про Статус Об'єктів:** Чи є об'єкт `person` замороженим? А об'єкт `person.address`?
4.  **Про Можливі Зміни:** Виходячи з відповідей на попередні питання, які з наведених операцій будуть успішними?