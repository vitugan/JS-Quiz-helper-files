### ПИТАННЯ 120. Що буде виведено?

```javascript
const groceries = ['banana', 'apple', 'peanuts'];

if (groceries.indexOf('banana')) {
  console.log('We have to buy bananas!');
} else {
  console.log(`We don't have to buy bananas!`);
}
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `indexOf`:** Яке числове значення повертає `groceries.indexOf('banana')`?
2.  **Про `if` умову:** Чи є значення, яке ви отримали в попередньому питанні, "правдивим" (truthy) чи "хибним" (falsy) в контексті умови `if`?
3.  **Про Falsy Значення:** Які значення в JavaScript вважаються "хибними" (falsy)?
4.  **Про Альтернативний Сценарій:** Що б вивело в консоль, якби ми шукали `groceries.indexOf('peanuts')`? А якби `groceries.indexOf('orange')`?