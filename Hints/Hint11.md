### ПИТАННЯ 11. Що буде виведено?

```javascript
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}

const member = new Person('Lydia', 'Hallie');
Person.getFullName = function() {
  return `${this.firstName} ${this.lastName}`;
};

console.log(member.getFullName());
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Тип Функції/Змінної:** Куди був доданий метод `getFullName`? Безпосередньо до об'єкта-функції `Person` чи до її `prototype`?
2.  **Про Область Видимості/this:** Звідки екземпляри (такі як `member`) успадковують свої спільні методи?
3.  **Про Порядок Виконання:** Чи має екземпляр `member` доступ до методів, які були додані безпосередньо до його функції-конструктора `Person`?
4.  **Про Приведення Типів/NaN:** Як потрібно було б змінити код, щоб `member.getFullName()` запрацювало? (Підказка: `Person.prototype...`)
