### ПИТАННЯ 148. Що буде виведено?

```javascript
const user = {
	email: "e@mail.com",
	password: "12345"
}

const updateUser = ({ email, password }) => {
	if (email) {
		Object.assign(user, { email })
	}

	if (password) {
		user.password = password
	}

	return user
}

const updatedUser = updateUser({ email: "new@email.com" })

console.log(updatedUser === user)
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
true
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Мутація об'єкта.** Функція `updateUser` не створює новий об'єкт. Вона безпосередньо змінює (мутує) глобальний об'єкт `user`. І `Object.assign(user, ...)` і `user.password = ...` змінюють властивості оригінального об'єкта `user`.

2.  **Пояснення Концепції 2: Повернення посилання.** Функція `updateUser` в кінці повертає `user`. Оскільки об'єкти в JavaScript передаються за посиланням, вона повертає посилання на той самий глобальний об'єкт `user`, який вона щойно змінила.

3.  **Пояснення Концепції 3: Порівняння об'єктів (`===`).** Оператор суворої рівності `===` при порівнянні об'єктів перевіряє, чи вказують обидві змінні на один і той самий об'єкт у пам'яті. Він не порівнює їх вміст.

4.  **Висновок:**
    *   `updateUser` змінює глобальний об'єкт `user`.
    *   `updateUser` повертає посилання на цей же глобальний об'єкт `user`.
    *   Змінна `updatedUser` отримує це посилання.
    *   Тепер і `user`, і `updatedUser` вказують на один і той самий об'єкт.
    *   Тому порівняння `updatedUser === user` повертає `true`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Object.assign():** [Object.assign() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
2.  **Порівняння об'єктів в JavaScript:** [Object equality in JavaScript - javascript.info](https://javascript.info/object-comparison) | [How to Compare Objects in JavaScript - freeCodeCamp](https://www.freecodecamp.org/news/how-to-compare-objects-in-javascript/)
