### ПИТАННЯ 98. Що буде виведено?

```javascript
const getList = ([x, ...y]) => [x, y];
const getUser = user => { name: user.name, age: user.age };

const list = [1, 2, 3, 4];
const user = { name: "Lydia", age: 21 };

console.log(getList(list));
console.log(getUser(user));
```

- A: `[1, [2, 3, 4]]` and `undefined` *(Відповідь у тесті була `SyntaxError`, але насправді буде `undefined`)*
- B: `[1, [2, 3, 4]]` and `{ name: "Lydia", age: 21 }`
- C: `[1, 2, 3, 4]` and `{ name: "Lydia", age: 21 }`
- D: `Error` and `{ name: "Lydia", age: 21 }`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
[ 1, [ 2, 3, 4 ] ]
undefined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє деструктуризацію в параметрах та неявне повернення зі стрілкових функцій.

1.  **Аналіз `getList`:**
    -   `const getList = ([x, ...y]) => [x, y];` — ця стрілкова функція використовує деструктуризацію масиву прямо в списку аргументів.
    -   Коли ми викликаємо `getList([1, 2, 3, 4])`, відбувається наступне: `[x, ...y]` зіставляється з `[1, 2, 3, 4]`.
    -   `x` отримує перший елемент, тобто `1`.
    -   `...y` (залишкові параметри) збирає решту елементів у новий масив: `[2, 3, 4]`.
    -   Функція повертає новий масив `[x, y]`, що еквівалентно `[1, [2, 3, 4]]`. Це і виводиться в першому `console.log`.

2.  **Аналіз `getUser`:**
    -   `const getUser = user => { name: user.name, age: user.age };` — це стрілкова функція, тіло якої взято у фігурні дужки `{}`.
    -   **Ключовий момент:** Коли тіло стрілкової функції взято у фігурні дужки, JavaScript сприймає його як **блок коду**, а не як об'єкт для повернення. Щоб стрілкова функція неявно повернула об'єкт, його потрібно взяти в круглі дужки: `user => ({ name: user.name, age: user.age })`.
    -   У нашому випадку, `name: user.name` та `age: user.age` інтерпретуються як мітки (labels), а не як властивості об'єкта. Це валідний, хоча і рідко вживаний синтаксис.
    -   Оскільки в тілі функції немає явного оператора `return`, функція за замовчуванням повертає `undefined`.

3.  **Висновок:**
    -   `getList` коректно деструктурує масив і повертає новий масив.
    -   `getUser` через відсутність круглих дужок навколо об'єкта не повертає нічого (тобто, повертає `undefined`).

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Деструктуризація в параметрах функції:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#destructuring_function_arguments)
2.  **Повернення об'єктів зі стрілкових функцій:** [MDN Web Docs (Arrow functions - Returning object literals)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#returning_object_literals)
