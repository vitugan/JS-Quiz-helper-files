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

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
TypeError: member.getFullName is not a function
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Функції-конструктори (**Constructor Functions**):** `Person` — це функція-конструктор, призначена для створення об'єктів. Коли ми викликаємо `new Person('Lydia', 'Hallie')`, створюється новий об'єкт, і `this` всередині конструктора посилається на цей об'єкт. Так, `member` стає об'єктом `{ firstName: 'Lydia', lastName: 'Hallie' }`.

2.  **Пояснення Концепції 2: Функції — це об'єкти:** Як ми бачили в попередньому питанні, функції в JavaScript самі по собі є об'єктами. Рядок `Person.getFullName = function() { ... };` додає новий метод `getFullName` безпосередньо до об'єкта-функції `Person`. Це те саме, що додати властивість до будь-якого іншого об'єкта. Цей метод тепер існує на `Person`, але не на екземплярах, створених за допомогою `Person`.

3.  **Пояснення Концепції 3: Прототипи (**Prototypes**):** Екземпляри (`member`) не мають прямого доступу до властивостей своєї функції-конструктора (`Person`). Вони успадковують властивості та методи від *прототипу* конструктора (`Person.prototype`). Оскільки ми додали `getFullName` до самого `Person`, а не до `Person.prototype`, екземпляр `member` нічого про цей метод не знає.

4.  **Висновок:** Коли код намагається викликати `member.getFullName()`, JavaScript шукає метод `getFullName` на об'єкті `member`. Не знаходить. Потім він шукає в прототипі `Person.prototype`. Там його теж немає. Пошук завершується невдачею, і оскільки `member.getFullName` є `undefined`, спроба викликати його як функцію призводить до `TypeError`.

   **Як це виправити?** Щоб метод був доступний усім екземплярам, його потрібно додати до прототипу: `Person.prototype.getFullName = function() { ... };`

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Прототипи в JavaScript:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) | [JavaScript.info](https://uk.javascript.info/prototype-inheritance)
2.  **Функції-конструктори:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/Function) | [JavaScript.info](https://uk.javascript.info/constructor-new)