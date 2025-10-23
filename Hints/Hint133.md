### ПИТАННЯ 133. Що буде виведено?

```javascript
const myPromise = Promise.resolve(Promise.resolve('Promise'));

function funcOne() {
  setTimeout(() => console.log('Timeout 1!'), 0);
  myPromise.then(res => res).then(res => console.log(`${res} 1!`));
  console.log('Last line 1!');
}

async function funcTwo() {
  const res = await myPromise;
  console.log(`${res} 2!`)
  setTimeout(() => console.log('Timeout 2!'), 0);
  console.log('Last line 2!');
}

funcOne();
funcTwo();
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Порядок Виконання:** Що виконується в першу чергу: синхронний код, колбеки промісів чи колбеки `setTimeout`?
2.  **Про Мікро- та Макрозавдання:** До якого типу завдань належить `.then()`? А до якого `setTimeout()`? Який тип має вищий пріоритет?
3.  **Про `await`:** Як `await` впливає на виконання `async` функції? Чи зупиняє він весь скрипт, чи тільки свою функцію?
4.  **Про Чергу:** Складіть уявну чергу завдань: що потрапляє в чергу мікрозавдань, а що — в чергу макрозавдань, і в якому порядку вони будуть викликані?