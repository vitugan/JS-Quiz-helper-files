### ПИТАННЯ 116. Що буде виведено?

```javascript
const person = {
  name: 'Lydia',
  age: 21,
};

const changeAge = (x = { ...person }) => (x.age += 1);
const changeAgeAndName = (x = { ...person }) => {
  x.age += 1;
  x.name = 'Sarah';
};

changeAge(person);
changeAgeAndName();

console.log(person);
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{ name: 'Lydia', age: 22 }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** У JavaScript об'єкти передаються за посиланням (**Pass by Reference**). Коли ми викликаємо `changeAge(person)`, функція `changeAge` отримує пряме посилання на об'єкт `person`. Тому, коли ми змінюємо `x.age`, ми насправді змінюємо `person.age`.

2.  **Пояснення Концепції 2:** Функції `changeAge` та `changeAgeAndName` мають параметр за замовчуванням `x = { ...person }` (**Default Parameters with Spread**). Цей параметр створює *новий* об'єкт, який є поверхневою копією `person`, але тільки якщо функція викликається *без аргументів*.
    *   При виклику `changeAge(person)` ми передаємо аргумент, тому параметр за замовчуванням ігнорується. `x` стає посиланням на оригінальний `person`. `person.age` збільшується до `22`.
    *   При виклику `changeAgeAndName()` ми не передаємо аргументів. Тому `x` стає новим об'єктом `{ name: 'Lydia', age: 22 }`. Зміни `x.age` та `x.name` відбуваються в цій копії і не впливають на оригінальний об'єкт `person`.

3.  **Висновок:** Перший виклик функції змінив оригінальний об'єкт `person`, збільшивши його вік. Другий виклик працював з копією, тому його зміни не вплинули на `person`. В результаті, `person` має змінений вік, але оригінальне ім'я.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Параметри за замовчуванням:** [Default parameters - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters) | [ES6 Default Parameters](https://www.javascripttutorial.net/es6/javascript-default-parameters/)
2.  **Передача за посиланням чи за значенням:** [Is JavaScript a pass-by-reference or pass-by-value language?](https://stackoverflow.com/questions/518000/is-javascript-a-pass-by-reference-or-pass-by-value-language) | [Pass by value and Pass by reference in JavaScript](https://www.geeksforgeeks.org/pass-by-value-and-pass-by-reference-in-javascript/)