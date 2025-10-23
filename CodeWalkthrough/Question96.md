### ПИТАННЯ 96. Що буде виведено?

```javascript
class Person {
  constructor() {
    this.name = 'Lydia';
  }
}

Person = class AnotherPerson {
  constructor() {
    this.name = 'Sarah';
  }
};

const member = new Person();
console.log(member.name);
```

- A: `"Lydia"`
- B: `"Sarah"`
- C: `Error: cannot redeclare Person`
- D: `SyntaxError`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Sarah
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє переприсвоєння змінної, яка містить клас.

1.  **Пояснення Концепції 1: Оголошення класів (`class`):** В JavaScript оголошення класу (`class Person { ... }`) створює змінну (`Person`), яка містить конструктор класу. Важливо, що класи, оголошені таким чином, **не є константами**. Їх можна переприсвоїти, якщо вони не були оголошені за допомогою `const`.

2.  **Пояснення Концепції 2: Класові вирази (**Class Expressions**):** Клас можна визначити і за допомогою виразу, так само як і функцію. У рядку `Person = class AnotherPerson { ... };` ми створюємо новий класовий вираз і присвоюємо його змінній `Person`.

3.  **Аналіз коду крок за кроком:**
    1.  `class Person { ... }` — створюється змінна `Person`, яка посилається на клас, що встановлює `this.name = 'Lydia'`.
    2.  `Person = class AnotherPerson { ... };` — ми **переприсвоюємо** змінну `Person`. Тепер вона посилається на абсолютно новий клас (`AnotherPerson`), конструктор якого встановлює `this.name = 'Sarah'`. Початковий клас `Person` втрачено (якщо на нього не було інших посилань).
    3.  `const member = new Person();` — ми створюємо новий екземпляр, використовуючи **поточне** значення змінної `Person`. На цей момент `Person` посилається на `AnotherPerson`.
    4.  Виконується конструктор `AnotherPerson`, який встановлює `this.name = 'Sarah'` для нового екземпляра `member`.

4.  **Висновок:** `console.log(member.name)` виводить властивість `name` щойно створеного об'єкта, яка дорівнює `"Sarah"`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Класові вирази (Class expressions):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/class)
2.  **Оголошення класів:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/class)
