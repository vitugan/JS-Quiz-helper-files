### ПИТАННЯ 90. Що буде виведено?

```javascript
class Person {
  constructor(name) {
    this.name = name;
  }
}

const member = new Person('John');
console.log(typeof member);
```

- A: `"class"`
- B: `"function"`
- C: `"object"`
- D: `"string"`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
object
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє тип екземпляра класу.

1.  **Пояснення Концепції 1: Класи в JavaScript:** Синтаксис `class` був введений в ES6 як "синтаксичний цукор" над існуючим у JavaScript прототипним наслідуванням. Клас — це, по суті, шаблон для створення об'єктів. Сам по собі клас є особливим типом функції.

2.  **Пояснення Концепції 2: Оператор `new` та екземпляри:** Коли ви використовуєте ключове слово `new` з класом (наприклад, `new Person('John')`), ви створюєте **екземпляр** (instance) цього класу. Екземпляр — це конкретний об'єкт, створений за шаблоном класу.

3.  **Пояснення Концепції 3: Оператор `typeof`:** Оператор `typeof` повертає рядок, що вказує на тип операнда. Важливо пам'ятати, що `typeof` не має значення `"class"`. Для більшості складних структур даних (включаючи масиви, `null` та екземпляри класів) він повертає `"object"`.

4.  **Аналіз коду:**
    1.  `const member = new Person('John');` — створюється новий об'єкт, який є екземпляром класу `Person`. Цей об'єкт присвоюється змінній `member`.
    2.  `console.log(typeof member);` — ми перевіряємо тип значення, що зберігається у змінній `member`.
    3.  Оскільки `member` є екземпляром класу, тобто об'єктом, `typeof` повертає рядок `"object"`.

5.  **Висновок:** `console.log` виводить `"object"`, тому що будь-який екземпляр, створений з класу, є об'єктом.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Класи:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
2.  **Оператор `typeof`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
3.  **Оператор `new`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new)
