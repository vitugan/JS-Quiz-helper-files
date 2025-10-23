### ПИТАННЯ 141. Що буде виведено?

```javascript
const person = {
  name: 'Lydia Hallie',
  hobbies: ['coding'],
};

function addHobby(hobby, hobbies = person.hobbies) {
  hobbies.push(hobby);
  return hobbies;
}

addHobby('running', []);
addHobby('dancing');
addHobby('baking', person.hobbies);

console.log(person.hobbies);
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
["coding", "dancing", "baking"]
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Параметри за замовчуванням та посилання на об'єкти.** Параметр `hobbies` у функції `addHobby` має значення за замовчуванням `person.hobbies`. Важливо, що це не копія масиву, а пряме посилання на масив `hobbies` в об'єкті `person`.

2.  **Пояснення Концепції 2: Передача за посиланням.** Масиви в JavaScript є об'єктами і передаються у функції за посиланням. Це означає, що якщо ви змінюєте масив всередині функції (наприклад, за допомогою `.push()`), ви змінюєте оригінальний масив.

3.  **Аналіз викликів:**
    *   **`addHobby('running', [])`:** Ми передаємо *новий, порожній масив* як другий аргумент. Отже, `'running'` додається до цього порожнього масиву. Оригінальний `person.hobbies` не зачіпається. Він залишається `['coding']`.
    *   **`addHobby('dancing')`:** Ми не передаємо другий аргумент, тому використовується значення за замовчуванням — посилання на `person.hobbies`. `'dancing'` додається до `person.hobbies`. Тепер він стає `['coding', 'dancing']`.
    *   **`addHobby('baking', person.hobbies)`:** Ми явно передаємо посилання на `person.hobbies`. `'baking'` додається до цього ж масиву. Тепер він стає `['coding', 'dancing', 'baking']`.

4.  **Висновок:** Перший виклик не вплинув на `person.hobbies`, але другий і третій додали до нього нові елементи. Тому фінальний результат — це масив з трьома хобі.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Параметри за замовчуванням:** [Default parameters - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
2.  **Передача за посиланням чи за значенням:** [Is JavaScript a pass-by-reference or pass-by-value language?](https://stackoverflow.com/questions/518000/is-javascript-a-pass-by-reference-or-pass-by-value-language)
