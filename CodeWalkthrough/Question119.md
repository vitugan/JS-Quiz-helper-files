### ПИТАННЯ 119. Що буде виведено?

```javascript
const person = {
  firstName: 'Lydia',
  lastName: 'Hallie',
  pet: {
    name: 'Mara',
    breed: 'Dutch Tulip Hound',
  },
  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  },
};

console.log(person.pet?.name);
console.log(person.pet?.family?.name);
console.log(person.getFullName?.());
console.log(member.getLastName?.());
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Mara
undefined
Lydia Hallie
ReferenceError: member is not defined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Оператор опціонального ланцюжка (`?.`) (**Optional Chaining**) дозволяє безпечно доступатися до вкладених властивостей об'єкта. Якщо якась частина ланцюжка є `null` або `undefined`, вираз зупиняється і повертає `undefined`, замість того, щоб викликати помилку.
    *   `person.pet?.name`: `person.pet` існує, тому ми безпечно отримуємо `name`, що є 'Mara'.
    *   `person.pet?.family?.name`: `person.pet` існує, але `person.pet.family` - ні (воно `undefined`). Ланцюжок переривається, і вираз повертає `undefined`.

2.  **Пояснення Концепції 2:** Опціональний ланцюжок також працює з викликами функцій (`?.()`). Він перевіряє, чи існує функція, перш ніж її викликати. Якщо функція не існує, вираз повертає `undefined`.
    *   `person.getFullName?.()`: Властивість `getFullName` існує і є функцією, тому вона викликається, і повертається 'Lydia Hallie'.

3.  **Пояснення Концепції 3:** Опціональний ланцюжок не рятує від помилки `ReferenceError`, якщо сам початковий об'єкт не був оголошений.
    *   `member.getLastName?.()`: Змінна `member` ніколи не була оголошена. Спроба доступу до неї призводить до `ReferenceError`, і опціональний ланцюжок тут не допомагає.

4.  **Висновок:** Опціональний ланцюжок є потужним інструментом для уникнення помилок при роботі з потенційно відсутніми властивостями або методами, але він не може виправити помилки, пов'язані з доступом до неоголошених змінних.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Опціональний ланцюжок (?.)**: [Optional chaining (?.) - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining) | [JavaScript Optional Chaining on Objects and Functions](https://www.freecodecamp.org/news/javascript-optional-chaining-on-objects-and-functions/)
