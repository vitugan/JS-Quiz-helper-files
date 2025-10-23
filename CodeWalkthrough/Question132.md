### ПИТАННЯ 132. Що буде виведено?

```javascript
class Counter {
  constructor() {
    this.count = 0;
  }

  increment() {
    this.count++;
  }
}

const counterOne = new Counter();
counterOne.increment();
counterOne.increment();

const counterTwo = counterOne;
counterTwo.increment();

console.log(counterOne.count);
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

1.  **Пояснення Концепції 1:** У JavaScript екземпляри класів є об'єктами. Коли ми створюємо `const counterOne = new Counter()`, ми створюємо новий об'єкт з властивістю `count`, що дорівнює `0`.

2.  **Пояснення Концепції 2:** Об'єкти в JavaScript передаються та присвоюються за посиланням (**Pass by Reference**). Коли ми виконуємо `const counterTwo = counterOne;`, ми не створюємо новий лічильник. Замість цього, `counterTwo` стає просто іншим ім'ям (посиланням) для того ж самого об'єкта, на який вказує `counterOne`.

3.  **Висновок:**
    *   `counterOne.increment()` викликається двічі, збільшуючи `count` до `2`.
    *   `counterTwo` присвоюється посилання на `counterOne`. Тепер обидві змінні вказують на один і той самий об'єкт.
    *   `counterTwo.increment()` викликається один раз. Оскільки `counterTwo` і `counterOne` — це один і той самий об'єкт, `count` цього об'єкта збільшується до `3`.
    *   `console.log(counterOne.count)` виводить фінальне значення `count` цього єдиного об'єкта, яке дорівнює `3`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Класи в JavaScript:** [Classes - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) | [JavaScript Classes - javascript.info](https://javascript.info/class)
2.  **Передача за посиланням чи за значенням:** [Is JavaScript a pass-by-reference or pass-by-value language?](https://stackoverflow.com/questions/518000/is-javascript-a-pass-by-reference-or-pass-by-value-language) | [JavaScript Pass by Value vs Pass by Reference - freeCodeCamp](https://www.freecodecamp.org/news/pass-by-value-and-pass-by-reference-in-javascript/)
