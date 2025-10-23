### ПИТАННЯ 92. Що буде виведено?

```javascript
function giveLydiaPizza() {
  return 'Here is pizza!';
}

const giveLydiaChocolate = () =>
  "Here's chocolate... now go hit the gym already.";

console.log(giveLydiaPizza.prototype);
console.log(giveLydiaChocolate.prototype);
```

- A: `{ constructor: ...}` `{ constructor: ...}`
- B: `{}` `{ constructor: ...}`
- C: `{ constructor: ...}` `{}`
- D: `{ constructor: ...}` `undefined`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде (може дещо відрізнятися в різних середовищах):

```
{ constructor: [Function: giveLydiaPizza] }
undefined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє різницю у властивостях звичайних та стрілкових функцій.

1.  **Пояснення Концепції 1: Властивість `prototype`:** У JavaScript **звичайні функції**, оголошені через `function`, автоматично отримують властивість `prototype`. Ця властивість є об'єктом, який містить, як мінімум, властивість `constructor`, що посилається назад на саму функцію. Цей об'єкт `prototype` використовується, коли функція виступає в ролі конструктора (викликається з `new`) для створення ланцюжка прототипів для нових об'єктів.

2.  **Пояснення Концепції 2: Стрілкові функції (`=>`):** Стрілкові функції були введені в ES6 і мають кілька ключових відмінностей від звичайних функцій. Одна з них полягає в тому, що вони **не мають** власної властивості `prototype`. Вони є "легшими" і не призначені для використання як конструктори (спроба викликати стрілкову функцію з `new` призведе до `TypeError`).

3.  **Аналіз коду:**
    1.  `giveLydiaPizza` — це звичайна функція. Вона має властивість `prototype`, яка є об'єктом. `console.log(giveLydiaPizza.prototype)` виводить цей об'єкт.
    2.  `giveLydiaChocolate` — це стрілкова функція. Вона не має властивості `prototype`. `console.log(giveLydiaChocolate.prototype)` намагається отримати доступ до неіснуючої властивості, що повертає `undefined`.

4.  **Висновок:** Наявність властивості `.prototype` є однією з фундаментальних відмінностей між звичайними та стрілковими функціями.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Прототипи:** [MDN Web Docs (Object.prototype)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype)
2.  **Стрілкові функції:** [MDN Web Docs (Arrow functions)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#no_prototype)
