### ПИТАННЯ 152. Що буде виведено?

```javascript
const promise1 = Promise.resolve('First')
const promise2 = Promise.resolve('Second')
const promise3 = Promise.reject('Third')
const promise4 = Promise.resolve('Fourth')

const runPromises = async () => {
	const res1 = await Promise.all([promise1, promise2])
	const res2  = await Promise.all([promise3, promise4])
	return [res1, res2]
}

runPromises()
	.then(res => console.log(res))
	.catch(err => console.log(err))
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про `Promise.all`:** Що відбувається, коли `Promise.all` отримує масив промісів, і один з них відхилено (rejected)?
2.  **Про `promise3`:** Який стан має `promise3`?
3.  **Про Другий `await`:** Що станеться на рядку `const res2 = await Promise.all(...)`? Чи буде цей `await` успішним?
4.  **Про `async/await` та Помилки:** Коли `await` зустрічає відхилений проміс всередині `async` функції, що відбувається з виконанням цієї функції? Який блок коду (`.then` чи `.catch`) буде викликано після `runPromises()`?