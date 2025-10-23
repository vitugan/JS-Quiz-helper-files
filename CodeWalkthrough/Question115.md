### ПИТАННЯ 115. Which method(s) will return the value `'Hello world!'`?

```javascript
const myMap = new Map();
const myFunc = () => 'greeting';

myMap.set(myFunc, 'Hello world!');

//1
myMap.get('greeting');
//2
myMap.get(myFunc);
//3
myMap.get(() => 'greeting');
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
// 1. undefined
// 2. 'Hello world!'
// 3. undefined
```

Отже, правильний метод – **2**.

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** Об'єкт `Map` у JavaScript дозволяє зберігати пари ключ-значення, де ключем може бути будь-який тип даних, включно з функціями (**Map with function keys**). У нашому випадку, ми використовуємо функцію `myFunc` як ключ для збереження значення `'Hello world!'`.

2.  **Пояснення Концепції 2:** У JavaScript функції є об'єктами. Коли ви порівнюєте об'єкти (включно з функціями), вони порівнюються за посиланням, а не за вмістом (**Object reference equality**).
    *   `myMap.get(myFunc)` працює, тому що ми використовуємо той самий об'єкт функції (`myFunc`), який використовували для встановлення значення.
    *   `myMap.get(() => 'greeting')` не працює, тому що ми створюємо *новий*, анонімний об'єкт функції. Хоча код цієї функції ідентичний `myFunc`, це інше посилання в пам'яті, а отже, інший ключ для `Map`.

3.  **Висновок:** Щоб отримати значення з `Map`, ви повинні надати точний ключ, який був використаний для його збереження. Оскільки ключем є об'єкт функції `myFunc`, тільки передача `myFunc` до методу `get` дозволить отримати відповідне значення.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Map у JavaScript:** [Map - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) | [JavaScript Maps – How They Work, and When to Use Them](https://www.freecodecamp.org/news/javascript-maps-how-they-work-and-when-to-use-them/)
2.  **Порівняння функцій у JavaScript:** [Function equality check in JavaScript](https://stackoverflow.com/questions/5222595/function-equality-check-in-javascript) | [JavaScript Function Equality](https://www.samanthaming.com/pictorials/javascript-function-equality/)