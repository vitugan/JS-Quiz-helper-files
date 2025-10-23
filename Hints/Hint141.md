### ПИТАННЯ 141. Що буде виведено?

```javascript
const person = {
  name: 'Lydia Hallie',
  hobbies: ['coding'],
};

function addHobby(hobby, hobbies = person.hobbies) {
  hobbies.push(hobby);
  return hobbies;
}

addHobby('running', []);
addHobby('dancing');
addHobby('baking', person.hobbies);

console.log(person.hobbies);
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Перший Виклик:** У виклику `addHobby('running', [])`, до якого саме масиву додається `'running'`? Чи впливає це на `person.hobbies`?
2.  **Про Другий Виклик:** У виклику `addHobby('dancing')`, який масив використовується для параметра `hobbies`? Чому?
3.  **Про Третій Виклик:** У виклику `addHobby('baking', person.hobbies)`, чим є параметр `hobbies`? Це копія `person.hobbies` чи посилання на нього?
4.  **Про Посилання:** Пам'ятайте, що масиви — це об'єкти. Як передаються об'єкти у функції в JavaScript — за значенням чи за посиланням?