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

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
Third
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: `Promise.all()`**. Цей метод приймає масив промісів і повертає новий проміс. Цей новий проміс буде успішно виконаний, тільки якщо *всі* проміси в масиві будуть успішно виконані.

2.  **Пояснення Концепції 2: Поведінка `Promise.all()` при помилці.** Якщо хоча б *один* з промісів у масиві буде відхилено (rejected), `Promise.all()` негайно відхиляється з причиною відхилення цього першого промісу. Він не чекає на завершення інших.

3.  **Аналіз виконання:**
    *   Викликається функція `runPromises`.
    *   `const res1 = await Promise.all([promise1, promise2])`: `promise1` і `promise2` успішні. `Promise.all` чекає на їх виконання і `res1` отримує значення `['First', 'Second']`.
    *   `const res2 = await Promise.all([promise3, promise4])`: `promise3` є відхиленим промісом (`Promise.reject('Third')`).
    *   Як тільки `Promise.all` бачить перший відхилений проміс (`promise3`), він негайно відхиляється з тією ж причиною (`'Third'`).
    *   Оскільки `await` зустрів відхилений проміс, вся `async` функція `runPromises` зупиняється і повертає відхилений проміс з причиною `'Third'`.
    *   Ланцюжок викликів переходить до блоку `.catch(err => console.log(err))`.
    *   `err` дорівнює `'Third'`, і це значення виводиться в консоль.

4.  **Висновок:** Через "fail-fast" поведінку `Promise.all`, виконання `async` функції перервалося на другому `await`, і помилка була перехоплена блоком `.catch`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Promise.all():** [Promise.all() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) | [JavaScript Promise.all() - javascript.info](https://javascript.info/promise-api#promise-all)
