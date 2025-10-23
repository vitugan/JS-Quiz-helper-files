### ПИТАННЯ 154. Що буде виведено?

```javascript
const createMember = ({ email, address = {}}) => {
	const validEmail = /.+\@.+\..+/.test(email)
	if (!validEmail) throw new Error("Valid email pls")

	return {
		email,
		address: address ? address : null
	}
}

const member = createMember({ email: "my@email.com" })
console.log(member)
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
{ email: "my@email.com", address: {} }
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Деструктуризація та параметри за замовчуванням.** Функція `createMember` очікує один об'єкт як аргумент. Вона одразу деструктуризує його, витягуючи `email` та `address`. Для `address` встановлено значення за замовчуванням — порожній об'єкт `{}`.

2.  **Пояснення Концепції 2: "Правдиві" (Truthy) значення.** У JavaScript майже всі значення є "правдивими" при перетворенні на булевий тип, за винятком кількох "хибних" (falsy) значень (`false`, `0`, `""`, `null`, `undefined`, `NaN`). Важливо, що порожній об'єкт `{}` є **правдивим** (truthy) значенням.

3.  **Аналіз виконання:**
    *   Ми викликаємо `createMember({ email: "my@email.com" })`. Властивість `address` в аргументі відсутня.
    *   Тому параметр `address` всередині функції отримує своє значення за замовчуванням — `{}`.
    *   Далі виконується тернарний оператор `address ? address : null`.
    *   Оскільки `address` (який є `{}`) — це правдиве значення, умова `address ?` є істинною.
    *   Тернарний оператор повертає перше значення, тобто сам `address` (об'єкт `{}`).
    *   Функція повертає `{ email: "my@email.com", address: {} }`.

4.  **Висновок:** Через те, що порожній об'єкт є правдивим значенням, тернарний оператор повертає цей об'єкт, а не `null`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Параметри за замовчуванням:** [Default parameters - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
2.  **Truthy:** [Truthy - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)
