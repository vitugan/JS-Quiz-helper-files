### ПИТАННЯ 66. Який конструктор дозволить успішно розширити клас `Dog`?

```javascript
class Dog {
  constructor(name) {
    this.name = name;
  }
};

class Labrador extends Dog {
  // 1
  constructor(name, size) {
    this.size = size;
  }
  // 2
  constructor(name, size) {
    super(name);
    this.size = size;
  }
  // 3
  constructor(size) {
    super(name); // name is not defined here
    this.size = size;
  }
  // 4
  constructor(name, size) {
    this.name = name;
    this.size = size;
  }

};
```

- A: 1
- B: 2
- C: 3
- D: 4

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь: **B (конструктор 2)**.

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це теоретичне питання про правила наслідування класів в JavaScript.

1.  **Пояснення Концепції 1: Ключове слово `extends`:** Коли один клас розширює інший (`class Labrador extends Dog`), дочірній клас (`Labrador`) успадковує методи та властивості батьківського класу (`Dog`).

2.  **Пояснення Концепції 2: Виклик `super()` у конструкторі:** У дочірньому класі є суворе правило: ви **повинні** викликати `super()` *перед* тим, як використовувати ключове слово `this`. `super()` викликає конструктор батьківського класу. Це необхідно для того, щоб батьківський клас міг правильно ініціалізувати свою частину об'єкта.

3.  **Аналіз варіантів:**
    -   **Конструктор 1:** `this.size = size;` викликається *до* `super()`. Це призведе до `ReferenceError`, оскільки `this` ще не ініціалізовано.
    -   **Конструктор 2:** Спочатку викликається `super(name)`, що коректно передає аргумент `name` в конструктор батьківського класу `Dog`. Після цього `this` стає доступним, і ми можемо встановити `this.size = size`. **Це правильний варіант.**
    -   **Конструктор 3:** `super(name)` намагається викликати конструктор батька зі змінною `name`, але в цьому конструкторі немає параметра `name`. Це призведе до `ReferenceError`.
    -   **Конструктор 4:** Так само, як і в першому варіанті, `this.name = name;` викликається *до* `super()`, що призведе до `ReferenceError`.

4.  **Висновок:** При наслідуванні класів у конструкторі дочірнього класу обов'язково потрібно спочатку викликати `super()` (і передати в нього необхідні для батьківського конструктора аргументи), і лише потім можна працювати з `this`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Наслідування класів (`extends`):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends)
2.  **Оператор `super`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/super) | [JavaScript.info](https://javascript.info/class-inheritance#overriding-constructor)
