### ПИТАННЯ 136. Which of the following will modify the `person` object?

```javascript
const person = { name: 'Lydia Hallie' };

Object.seal(person);
```

- A: `person.name = "Evan Bacon"`
- B: `person.age = 21`
- C: `delete person.name`
- D: `Object.assign(person, { age: 21 })`

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `Object.seal()`:** Які три основні речі робить `Object.seal()` з об'єктом?
2.  **Про Додавання Властивостей:** Чи дозволяє `Object.seal()` додавати нові властивості до об'єкта?
3.  **Про Видалення Властивостей:** Чи дозволяє `Object.seal()` видаляти існуючі властивості?
4.  **Про Зміну Властивостей:** Чи дозволяє `Object.seal()` змінювати значення існуючих властивостей?