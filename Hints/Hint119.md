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

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Оператор `?.`:** Для чого використовується оператор `?.`? Яку проблему він вирішує?
2.  **Про Вкладені Властивості:** Що поверне `person.pet?.family`? А що поверне `person.pet?.family?.name`?
3.  **Про Виклик Функцій:** Чи можна використовувати `?.` для виклику методів об'єкта? Що станеться, якщо метод не існує?
4.  **Про Неоголошені Змінні:** Чи оголошена змінна `member`? Чи може оператор `?.` запобігти помилці, якщо сама змінна не існує?