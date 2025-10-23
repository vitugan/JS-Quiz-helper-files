### ПИТАННЯ 84. Що буде виведено?

```javascript
function checkAge(age) {
  if (age < 18) {
    const message = "Sorry, you're too young.";
  } else {
    const message = "Yay! You're old enough!";
  }

  return message;
}

console.log(checkAge(21));
```

- A: `"Sorry, you're too young."`
- B: `"Yay! You're old enough!"`
- C: `ReferenceError`
- D: `undefined`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
ReferenceError: message is not defined
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє блочну область видимості `const`.

1.  **Пояснення Концепції 1: Блочна область видимості (**Block Scope**):** Змінні, оголошені за допомогою `const` та `let`, мають **блочну область видимості**. Це означає, що вони існують і доступні лише всередині того блоку коду, в якому були оголошені. Блок — це все, що знаходиться між фігурними дужками `{}` (наприклад, тіло `if`, `else`, `for`, або просто пара дужок).

2.  **Аналіз коду крок за кроком:**
    1.  Викликається `checkAge(21)`.
    2.  Умова `if (21 < 18)` є хибною.
    3.  Виконується блок `else`. Всередині цього блоку оголошується **локальна** константа `message` зі значенням `"Yay! You're old enough!"`.
    4.  Блок `else` завершується. Константа `message`, яка була створена всередині нього, **знищується** і стає недоступною.
    5.  Виконується рядок `return message;`. Рушій JavaScript намагається знайти змінну `message` у поточній області видимості (в тілі функції `checkAge`, але поза блоками `if`/`else`).
    6.  Оскільки такої змінної тут не існує, JavaScript не може знайти посилання на неї.

3.  **Висновок:** Спроба повернути `message` поза блоком, де ця змінна була оголошена, призводить до помилки `ReferenceError`, оскільки змінна не визначена в тій області видимості, де до неї звертаються.

    **Як це виправити?** Потрібно було оголосити змінну `message` на рівні функції, а в блоках `if`/`else` лише присвоювати їй значення:
    ```javascript
    function checkAge(age) {
      let message; // Оголошуємо тут
      if (age < 18) {
        message = "Sorry, you're too young."; // Присвоюємо тут
      } else {
        message = "Yay! You're old enough!"; // Або тут
      }
      return message;
    }
    ```

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Області видимості (`let`, `const`):** [MDN Web Docs (let)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) | [JavaScript.info (Scope)](https://javascript.info/scope)
2.  **Різниця між `var`, `let` та `const`:** [freeCodeCamp](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
