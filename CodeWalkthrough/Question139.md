### ПИТАННЯ 139. Що буде виведено?

```javascript
class Counter {
  #number = 10

  increment() {
    this.#number++
  }

  getNum() {
    return this.#number
  }
}

const counter = new Counter()
counter.increment()

console.log(counter.#number)
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
SyntaxError: Private field '#number' must be declared in an enclosing class
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** У сучасних версіях JavaScript (ES2020+) класи підтримують приватні поля (**Private class fields**). Вони позначаються префіксом `#`. Головна ідея приватних полів — інкапсуляція, тобто приховування внутрішніх даних об'єкта від зовнішнього світу.

2.  **Пояснення Концепції 2:** Доступ до приватних полів можливий *тільки* зсередини тіла класу, в якому вони були оголошені. Будь-яка спроба прочитати або змінити приватне поле ззовні класу призведе до помилки.

3.  **Висновок:** У коді ми намагаємося виконати `console.log(counter.#number)` поза класом `Counter`. Оскільки `#number` є приватним полем, такий доступ заборонений на рівні синтаксису мови. Це не помилка часу виконання, як `ReferenceError` або `TypeError`, а саме синтаксична помилка (`SyntaxError`), оскільки рушій JavaScript бачить спробу нелегального доступу ще до виконання коду.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Приватні властивості класів:** [Private class features - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_class_fields) | [JavaScript Private Class Fields - freeCodeCamp](https://www.freecodecamp.org/news/javascript-private-class-fields/)
