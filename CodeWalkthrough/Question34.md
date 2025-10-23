### ПИТАННЯ 34. Що буде виведено?

```javascript
function sayHi() {
  return (() => 0)();
}

console.log(typeof sayHi());
```

- A: `"object"`
- B: `"number"`
- C: `"function"`
- D: `"undefined"`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
"number"
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє роботу IIFE.

1.  **Пояснення Концепції 1: Самовиконувана функція (**IIFE - Immediately Invoked Function Expression**):** Вираз `(() => 0)()` є прикладом IIFE. Це стрілкова функція `() => 0`, яка оголошується і негайно викликається за допомогою дужок `()` в кінці. Ця функція не приймає аргументів і одразу повертає значення `0`.

2.  **Аналіз функції `sayHi`:**
    -   Всередині `sayHi` знаходиться вираз `(() => 0)()`. 
    -   Ця IIFE виконується і повертає число `0`.
    -   Це значення `0` стає результатом, який повертає функція `sayHi`.

3.  **Аналіз `console.log`:**
    -   Спочатку викликається `sayHi()`. Як ми з'ясували, ця функція повертає число `0`.
    -   Тепер вираз для `console.log` виглядає так: `console.log(typeof 0)`.
    -   Оператор `typeof` застосовується до числа `0`.
    -   `typeof 0` повертає рядок `"number"`.

4.  **Висновок:** `console.log` виводить в консоль результат роботи оператора `typeof`, застосованого до результату роботи функції `sayHi`. Оскільки `sayHi` повертає `0`, а `typeof 0` є `"number"`, саме цей рядок і виводиться.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **IIFE (Immediately Invoked Function Expression):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/IIFE) | [JavaScript.info](https://javascript.info/iife)
2.  **Оператор `typeof`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
