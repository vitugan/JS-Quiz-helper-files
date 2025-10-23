### ПИТАННЯ 108. Який з цих методів модифікує оригінальний масив?

```javascript
const emojis = ['✨', '🥑', '😍'];

emojis.map(x => x + '✨');
emojis.filter(x => x !== '🥑');
emojis.find(x => x !== '🥑');
emojis.reduce((acc, cur) => acc + '✨');
emojis.slice(1, 2, '✨');
emojis.splice(1, 2, '✨');
```

- A: `All of them`
- B: `map` `reduce` `slice` `splice`
- C: `map` `slice` `splice`
- D: `splice`

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь: **D (`splice`)**.

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це теоретичне питання про мутуючі та немутуючі методи масивів.

1.  **Пояснення Концепції 1: Мутуючі vs. Немутуючі методи:**
    -   **Мутуючі (mutating)** методи змінюють оригінальний масив, на якому вони були викликані.
    -   **Немутуючі (non-mutating)** методи не змінюють оригінальний масив, а натомість повертають новий масив або інше значення.

2.  **Аналіз методів:**
    -   `emojis.map(...)`: **Немутуючий**. Створює і повертає *новий* масив з результатами колбеку.
    -   `emojis.filter(...)`: **Немутуючий**. Створює і повертає *новий* масив з елементами, що пройшли перевірку.
    -   `emojis.find(...)`: **Немутуючий**. Повертає *значення* першого знайденого елемента, не змінюючи масив.
    -   `emojis.reduce(...)`: **Немутуючий**. Повертає *одне* фінальне значення, не змінюючи масив.
    -   `emojis.slice(...)`: **Немутуючий**. Повертає *новий* масив, що є "зрізом" (копією частини) оригінального.
    -   `emojis.splice(...)`: **Мутуючий**. Змінює вміст масиву, видаляючи, замінюючи або додаючи елементи. Він **модифікує оригінальний масив** `emojis`.

3.  **Висновок:** З усього переліку лише `splice` є методом, який безпосередньо змінює вихідний масив. Це робить його потужним, але й потенційно небезпечним інструментом, якщо ви не очікуєте такої поведінки. У функціональному програмуванні перевага надається немутуючим методам.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **`Array.prototype.splice()`:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
2.  **Мутуючі методи масивів (список):** [MDN Web Docs (Mutator methods)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#mutator_methods)
3.  **Немутуючі методи масивів (список):** [MDN Web Docs (Accessor methods)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#accessor_methods) та [MDN Web Docs (Iteration methods)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#iteration_methods)
