### ПИТАННЯ 19. Що буде виведено?

```javascript
function getAge(...args) {
  console.log(typeof args);
}

getAge(21);
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
object
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Залишкові параметри (**Rest Parameters**):** Синтаксис `...args` у визначенні функції називається "залишковими параметрами". Він дозволяє зібрати всі аргументи, передані у функцію, в один масив. Навіть якщо передано лише один аргумент (як у нашому випадку `21`), `args` все одно стане масивом, що містить цей аргумент: `[21]`.

2.  **Пояснення Концепції 2: Оператор `typeof`:** Цей оператор повертає рядок, що вказує на тип операнда. Наприклад, `typeof 21` повернуло б `'number'`, а `typeof 'hello'` — `'string'`.

3.  **Пояснення Концепції 3: Тип масиву в JavaScript:** У JavaScript масиви є спеціалізованим типом об'єктів. Вони не є окремим примітивним типом даних. Тому, коли оператор `typeof` застосовується до масиву, він повертає `'object'`.

4.  **Висновок:** Функція `getAge` отримує аргумент `21`. Завдяки синтаксису залишкових параметрів, змінна `args` стає масивом `[21]`. Далі `console.log(typeof args)` перевіряє тип `args`. Оскільки `args` є масивом, а `typeof` для будь-якого масиву повертає `'object'`, саме цей рядок і виводиться в консоль.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Залишкові параметри (Rest parameters):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) | [JavaScript.info](https://javascript.info/rest-parameters-spread-operator)
2.  **Оператор `typeof`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
3.  **Тип даних `Array`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
