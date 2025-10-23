### ПИТАННЯ 124. Що буде виведено?

```javascript
async function* range(start, end) {
  for (let i = start; i <= end; i++) {
    yield Promise.resolve(i);
  }
}

(async () => {
  const gen = range(1, 3);
  for await (const item of gen) {
    console.log(item);
  }
})();
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
1
2
3
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1:** `async function*` оголошує асинхронний генератор (**Async Generator**). На відміну від звичайного генератора, він може використовувати `await` і повертає (через `yield`) проміси. У нашому випадку, генератор `range` на кожній ітерації циклу `yield`-ить проміс, який одразу ж вирішується зі значенням `i`.

2.  **Пояснення Концепції 2:** Цикл `for await...of` спеціально створений для ітерації по асинхронних ітерабельних об'єктах, якими є асинхронні генератори. Ключова особливість цього циклу в тому, що він автоматично "чекає" (`await`), поки кожен проміс, повернутий ітератором, не буде вирішено, і тільки потім присвоює вирішене значення змінній циклу (`item`).

3.  **Висновок:** Цикл `for await...of` отримує від генератора `range` проміси (`Promise.resolve(1)`, `Promise.resolve(2)`, `Promise.resolve(3)`). На кожній ітерації він чекає на вирішення чергового промісу, отримує з нього число (`1`, `2`, `3`) і виводить його в консоль.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Асинхронні генератори:** [Async iteration and generators - javascript.info](https://javascript.info/async-iterators-generators) | [Asynchronous generators - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AsyncGenerator)
2.  **Цикл `for await...of`:** [for await...of - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of) | [The for-await-of Loop in JavaScript](https://www.javascripttutorial.net/es-next/javascript-for-await-of/)
