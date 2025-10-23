### ПИТАННЯ 153. What should the value of `method` be to get `{ name: "Lydia", age: 22 }`?

```javascript
const keys = ["name", "age"]
const values = ["Lydia", 22]

const method = "fromEntries"
Object[method](keys.map((_, i) => {
	return [keys[i], values[i]]
})) // { name: "Lydia", age: 22 }
```

-----

## 🇺🇦 Фактичний Вивід

Правильна відповідь:

```
// C: fromEntries
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Створення пар `[ключ, значення]`.** Спочатку розглянемо вираз `keys.map(...)`. Метод `map` створює новий масив, застосовуючи функцію до кожного елемента. У нашому випадку, він проходить по масиву `keys` і для кожного індексу `i` створює підмасив `[keys[i], values[i]]`. Результатом `map` буде масив масивів (або "записів"): `[['name', 'Lydia'], ['age', 22]]`.

2.  **Пояснення Концепції 2: `Object.fromEntries()`.** Метод `Object.fromEntries()` приймає ітерабельний об'єкт (наприклад, масив) пар `[ключ, значення]` і перетворює їх на новий об'єкт.

3.  **Висновок:**
    *   `keys.map(...)` створює `[['name', 'Lydia'], ['age', 22]]`.
    *   Нам потрібен метод `Object`, який перетворить цей масив пар на об'єкт `{ name: "Lydia", age: 22 }`.
    *   Цю роботу виконує саме `Object.fromEntries()`.
    *   Тому, щоб `Object[method]` стало `Object.fromEntries`, змінна `method` повинна містити рядок `"fromEntries"`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Object.fromEntries():** [Object.fromEntries() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries) | [Object.fromEntries - javascript.info](https://javascript.info/object-from-entries)
