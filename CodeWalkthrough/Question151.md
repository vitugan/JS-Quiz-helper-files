### ПИТАННЯ 151. Що буде виведено?

```javascript
const user = {
	email: "my@email.com",
	updateEmail: email => {
		this.email = email
	}
}

user.updateEmail("new@email.com")
console.log(user.email)
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
my@email.com
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Лексичний `this` у стрілкових функціях.** На відміну від звичайних функцій, стрілкові функції (`=>`) не мають власного контексту `this`. Натомість, вони "успадковують" `this` з оточуючого (лексичного) контексту, в якому вони були створені.

2.  **Пояснення Концепції 2: Глобальний контекст.** Об'єкт `user` створюється в глобальній області видимості. Стрілкова функція `updateEmail` також створюється в цій області. Тому `this` всередині `updateEmail` посилається не на об'єкт `user`, а на глобальний об'єкт (`window` у браузері, `global` у Node.js).

3.  **Аналіз виконання:**
    *   `user.updateEmail("new@email.com")` викликає стрілкову функцію.
    *   Всередині неї, `this.email = "new@email.com"` намагається змінити властивість `email` глобального об'єкта (`window.email = "new@email.com"`), а не властивість об'єкта `user`.
    *   `console.log(user.email)` виводить в консоль властивість `email` об'єкта `user`, яка ніколи не змінювалася.

4.  **Висновок:** Через те, що стрілкові функції не прив'язують `this` до об'єкта, в якому вони визначені як метод, властивість `user.email` залишається незмінною. Щоб код працював, як очікувалося, потрібно було б використати звичайну функцію: `updateEmail: function(email) { this.email = email }`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Стрілкові функції:** [Arrow functions - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) | [Arrow functions revisited - javascript.info](https://javascript.info/arrow-functions-basics)
2.  **Ключове слово `this`:** [this - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) | [The `this` keyword - w3schools](https://www.w3schools.com/js/js_this.asp)
