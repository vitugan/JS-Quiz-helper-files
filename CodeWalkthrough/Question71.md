### ПИТАННЯ 71. Як ми можемо вивести в консоль закоментовані значення?

```javascript
function* startGame() {
  const answer = yield 'Do you love JavaScript?';
  if (answer !== 'Yes') {
    return "Oh wow... Guess we're done here";
  }
  return 'JavaScript loves you back ❤️';
}

const game = startGame();
// console.log(/* 1 */); // Має вивести: Do you love JavaScript?
// console.log(/* 2 */); // Має вивести: JavaScript loves you back ❤️
```

- A: `game.next("Yes").value` та `game.next().value`
- B: `game.next.value("Yes")` та `game.next.value()`
- C: `game.next().value` та `game.next("Yes").value`
- D: `game.next.value()` та `game.next.value("Yes")`

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь: **C**. 

```javascript
console.log(game.next().value); // Виведе: Do you love JavaScript?
console.log(game.next("Yes").value); // Виведе: JavaScript loves you back ❤️
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє передачу значень у генератор.

1.  **Пояснення Концепції 1: Двостороння комунікація з генераторами:** Генератори можуть не тільки "видавати" (`yield`) значення назовні, але й отримувати значення *ззовні* всередину. Значення, передане в метод `.next(value)`, стає результатом виконання останнього виразу `yield`, на якому генератор був призупинений.

2.  **Аналіз коду крок за кроком:**
    1.  `const game = startGame();` — створюється об'єкт-генератор, виконання ще не почалося.

    2.  **Перший `console.log`:** `game.next().value`
        -   Викликається `game.next()` (без аргументу).
        -   Генератор починає роботу і доходить до `yield 'Do you love JavaScript?'`.
        -   Він "видає" значення `'Do you love JavaScript?'` і **призупиняється**. Важливо: вираз `const answer = ...` ще не завершено.
        -   `.next()` повертає `{ value: 'Do you love JavaScript?', done: false }`.
        -   `.value` повертає `'Do you love JavaScript?'`, що і виводиться в консоль.

    3.  **Другий `console.log`:** `game.next("Yes").value`
        -   Викликається `game.next("Yes")`. Аргумент `"Yes"` передається *всередину* генератора.
        -   Виконання генератора відновлюється. Значення `"Yes"` стає результатом виразу `yield`, на якому ми зупинилися. Тобто, `const answer` отримує значення `"Yes"`.
        -   Перевіряється умова `if (answer !== 'Yes')`. `"Yes" !== "Yes"` є `false`.
        -   Блок `if` пропускається.
        -   Виконується `return 'JavaScript loves you back ❤️';`. Генератор завершує свою роботу, повертаючи це значення.
        -   `.next("Yes")` повертає `{ value: 'JavaScript loves you back ❤️', done: true }`.
        -   `.value` повертає `'JavaScript loves you back ❤️'`, що і виводиться в консоль.

3.  **Висновок:** Перший виклик `.next()` запускає генератор і отримує перше значення. Другий виклик `.next(value)` передає значення всередину генератора, що дозволяє йому продовжити роботу з цим значенням.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Передача значень у генератори:** [JavaScript.info (Generators - next(value))](https://javascript.info/generators#generators-next-value)
2.  **Функції-генератори:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*)
