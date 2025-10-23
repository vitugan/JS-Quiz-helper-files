### ПИТАННЯ 140. What's missing?

```javascript
const teams = [
  { name: 'Team 1', members: ['Paul', 'Lisa'] },
  { name: 'Team 2', members: ['Laura', 'Tim'] },
];

function* getMembers(members) {
  for (let i = 0; i < members.length; i++) {
    yield members[i];
  }
}

function* getTeams(teams) {
  for (let i = 0; i < teams.length; i++) {
    // ✨ SOMETHING IS MISSING HERE ✨
    yield* getMembers(teams[i].members)
  }
}

const obj = getTeams(teams);
obj.next(); // { value: "Paul", done: false }
obj.next(); // { value: "Lisa", done: false }
```

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь:

```
// B: yield* getMembers(teams[i].members)
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Функції-генератори (`function*`).** Генератори — це спеціальні функції, які можуть призупиняти своє виконання і повертати проміжні результати за допомогою ключового слова `yield`. Коли ви викликаєте генератор, він повертає об'єкт-ітератор.

2.  **Пояснення Концепції 2: Делегування з `yield*`.** Оператор `yield*` використовується для делегування виконання іншому генератору або ітерабельному об'єкту. Замість того, щоб повернути сам ітератор (як це зробив би `yield`), `yield*` проходить по всьому делегованому ітератору і повертає (yields) кожне його значення одне за одним.

3.  **Аналіз варіантів:**
    *   `yield getMembers(...)`: Цей варіант повернув би сам об'єкт-генератор, а не його значення. Перший виклик `obj.next()` дав би `{ value: (генератор getMembers), done: false }`.
    *   `yield* getMembers(...)`: Цей варіант "розпаковує" генератор `getMembers`. `getTeams` призупиняється, передає керування `getMembers`, і `getMembers` повертає 'Paul', потім 'Lisa'. Після цього керування повертається до `getTeams`, який переходить до наступної команди. Це саме те, що нам потрібно.
    *   `return ...`: `return` повністю завершив би роботу генератора `getTeams` після першої ітерації.

4.  **Висновок:** Щоб послідовно отримати всіх членів усіх команд, нам потрібно делегувати ітерацію від генератора `getTeams` до генератора `getMembers` для кожної команди. Для цього ідеально підходить оператор `yield*`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **yield*:** [yield* - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield*) | [Generator delegation with yield* - javascript.info](https://javascript.info/generator#generator-composition)
2.  **Генератори:** [Iterators and generators - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) | [Generators, advanced iteration - javascript.info](https://javascript.info/generators)
