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

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Параметри:** Коли викликається `createMember`, яке значення отримує параметр `address` всередині функції?
2.  **Про Truthy/Falsy:** Чи є порожній об'єкт `{}` "правдивим" (truthy) чи "хибним" (falsy) значенням?
3.  **Про Тернарний Оператор:** Виходячи з відповіді на попереднє питання, що поверне вираз `address ? address : null`?
4.  **Про Структуру Результату:** Яку фінальну структуру матиме об'єкт, що повертається з функції `createMember`?