### ПИТАННЯ 60. Що буде виведено?

```javascript
const user = { name: 'Lydia', age: 21 };
const admin = { admin: true, ...user };

console.log(admin);
```

- A: `{ admin: true, user: { name: "Lydia", age: 21 } }`
- B: `{ admin: true, name: "Lydia", age: 21 }`
- C: `{ admin: true, user: ["Lydia", 21] }`
- D: `{ admin: true }`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{ admin: true, name: 'Lydia', age: 21 }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, що демонструє використання оператора розповсюдження (spread syntax) для об'єктів.

1.  **Пояснення Концепції 1: Оператор розповсюдження для об'єктів (`...`):** Коли оператор `...` використовується всередині літерала об'єкта (`{}`), він "розпаковує" властивості іншого об'єкта і копіює їх (пари ключ-значення) в новий об'єкт. Це ефективний спосіб для поверхневого копіювання або об'єднання об'єктів.

2.  **Аналіз коду:**
    1.  `const user = { name: 'Lydia', age: 21 };` — створюється об'єкт `user`.
    2.  `const admin = { admin: true, ...user };` — створюється новий об'єкт `admin`. Розглянемо цей процес детальніше:
        -   Спочатку в новий об'єкт додається властивість `admin: true`.
        -   Потім оператор `...user` бере всі перелічувані властивості з об'єкта `user` (`name: 'Lydia'` та `age: 21`) і додає їх до об'єкта `admin`.
    3.  В результаті об'єкт `admin` об'єднує в собі властивості з обох джерел.

3.  **Висновок:** `console.log(admin)` виводить об'єкт, який містить і власну властивість `admin: true`, і скопійовані властивості з `user`. Результатом є один "плаский" об'єкт `{ admin: true, name: 'Lydia', age: 21 }`.

    **Що якби ключі збігалися?**
    Якби в `user` також був ключ `admin`, то значення з `user` перезаписало б попереднє. Порядок має значення.
    ```javascript
    const user = { name: 'Lydia', admin: false };
    const admin = { admin: true, ...user };
    // admin буде { admin: false, name: 'Lydia' }
    // тому що ...user йде після admin: true
    ```

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Оператор розповсюдження (Spread syntax) для об'єктів:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax#spread_in_object_literals)
2.  **Копіювання та об'єднання об'єктів:** [JavaScript.info](https://javascript.info/object-copy#spread-syntax)
