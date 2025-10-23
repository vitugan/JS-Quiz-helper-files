### ПИТАННЯ 102. Яким буде значення `output`?

```javascript
const myPromise = () => Promise.resolve('I have resolved!');

function firstFunction() {
  myPromise().then(res => console.log(res));
  console.log('second');
}

async function secondFunction() {
  console.log(await myPromise());
  console.log('second');
}

firstFunction();
secondFunction();
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Порядок Виконання:** У `firstFunction`, що виконається раніше: `console.log('second')` чи колбек у `.then()`?
2.  **Про Порядок Виконання:** У `secondFunction`, що робить `await`? Він зупиняє виконання всієї програми чи тільки `secondFunction`?
3.  **Про Порядок Виконання:** Що таке черга мікрозавдань (microtask queue) і коли вона обробляється відносно основного стеку викликів?
4.  **Про Порядок Виконання:** Прослідкуйте за порядком викликів `firstFunction()` та `secondFunction()` і тим, як їхні синхронні та асинхронні частини стають у чергу.
