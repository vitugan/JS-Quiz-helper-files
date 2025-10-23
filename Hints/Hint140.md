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
  }
}

const obj = getTeams(teams);
obj.next(); // { value: "Paul", done: false }
obj.next(); // { value: "Lisa", done: false }
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Генератори:** Що повертає виклик функції-генератора, наприклад `getMembers(['a', 'b'])`?
2.  **Про `yield` vs `yield*`:** Яка фундаментальна різниця між `yield` та `yield*`?
3.  **Про Делегування:** Ми хочемо, щоб генератор `getTeams` "передав" завдання ітерації по членам команди іншому генератору, `getMembers`. Який оператор призначений для такого "делегування"?
4.  **Про Результат:** Якби ми використали просто `yield getMembers(...)`, яким би було значення `value` в результаті першого виклику `obj.next()`?