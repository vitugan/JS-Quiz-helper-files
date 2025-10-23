### ПИТАННЯ 12. Що буде виведено?

```javascript
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}

const lydia = new Person('Lydia', 'Hallie');
const sarah = Person('Sarah', 'Smith');

console.log(lydia);
console.log(sarah);
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Person { firstName: 'Lydia', lastName: 'Hallie' }
undefined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Виклик з `new` (**`new` Keyword**):** Коли функція-конструктор `Person` викликається з ключовим словом `new` (як у `const lydia = new Person(...)`), відбуваються чотири речі:
    1.  Створюється новий порожній об'єкт.
    2.  `this` всередині функції `Person` встановлюється так, щоб посилатися на цей новий об'єкт.
    3.  Виконується код функції, який додає властивості `firstName` та `lastName` до цього об'єкта.
    4.  Функція неявно повертає цей новий об'єкт, який і присвоюється змінній `lydia`.
    Тому `console.log(lydia)` виводить створений об'єкт.

2.  **Пояснення Концепції 2: Виклик без `new` (**Regular Function Call**):** Коли `Person` викликається як звичайна функція (`const sarah = Person(...)`), ключове слово `new` відсутнє. У такому випадку `this` всередині функції посилається на глобальний об'єкт (`window` у браузері). Код `this.firstName = 'Sarah'` фактично створює глобальну змінну `window.firstName = 'Sarah'` (і так само для `lastName`). Сама функція `Person` не має інструкції `return`, тому за замовчуванням вона повертає `undefined`. Це значення `undefined` і присвоюється змінній `sarah`.

3.  **Висновок:** `lydia` є об'єктом, коректно створеним конструктором. `sarah` є `undefined`, тому що функція `Person` була викликана без `new`, нічого не повернула, а натомість "забруднила" глобальний об'єкт новими змінними.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Оператор `new`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new) | [JavaScript.info](https://uk.javascript.info/constructor-new)
2.  **Контекст `this` у функціях:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)