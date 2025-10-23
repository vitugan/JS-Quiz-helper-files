### ПИТАННЯ 100. Яким буде значення `output`?

```javascript
// 🎉✨ This is my 100th question! ✨🎉

const output = `${[] && 'Im'}possible!
You should${'' && `n't`} see a therapist after so much JavaScript lol`;

console.log(output); // Додамо console.log
```

- A: `possible! You should see a therapist after so much JavaScript lol`
- B: `Impossible! You should see a therapist after so much JavaScript lol`
- C: `possible! You shouldn't see a therapist after so much JavaScript lol`
- D: `Impossible! You shouldn't see a therapist after so much JavaScript lol`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Impossible!
You should see a therapist after so much JavaScript lol
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє роботу логічних операторів всередині шаблонних рядків.

1.  **Пояснення Концепції 1: Вирази в шаблонних рядках:** Все, що знаходиться всередині `${...}` в шаблонному рядку, є виразом, який JavaScript обчислює перед тим, як вставити результат у рядок.

2.  **Пояснення Концепції 2: Логічне "І" (`&&`):** Цей оператор працює так:
    -   Він обчислює операнди зліва направо.
    -   Якщо лівий операнд є **хибним (falsy)**, він повертає цей хибний операнд, не обчислюючи правий.
    -   Якщо лівий операнд є **істинним (truthy)**, він обчислює і повертає правий операнд.

3.  **Аналіз першого виразу: `${[] && 'Im'}`**
    -   Лівий операнд — `[]` (порожній масив).
    -   У JavaScript будь-який масив (навіть порожній) є **істинним (truthy)** значенням.
    -   Оскільки ліва частина істинна, оператор `&&` повертає правий операнд, тобто рядок `'Im'`.
    -   Цей рядок вставляється в `output`.

4.  **Аналіз другого виразу: `${'' && `n't`}`**
    -   Лівий операнд — `''` (порожній рядок).
    -   Порожній рядок є **хибним (falsy)** значенням.
    -   Оскільки ліва частина хибна, оператор `&&` повертає її (`''`) і не обчислює праву частину.
    -   У фінальний рядок вставляється порожній рядок `''`.

5.  **Збирання рядка `output`:**
    -   З першого виразу ми отримуємо `'Im'`.
    -   Далі йде текст `'possible!
You should'`.
    -   З другого виразу ми отримуємо `''` (порожній рядок).
    -   Далі йде текст `' see a therapist after so much JavaScript lol'`.
    -   Об'єднуючи все разом, отримуємо: `"Impossible!\nYou should see a therapist after so much JavaScript lol"`.

6.  **Висновок:** `console.log` виводить цей багаторядковий рядок.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Логічні оператори:** [MDN Web Docs (Logical operators)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators)
2.  **Істинні (Truthy) та хибні (Falsy) значення:** [MDN Web Docs (Truthy)](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) | [MDN Web Docs (Falsy)](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)

```