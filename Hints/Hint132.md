### ПИТАННЯ 132. Що буде виведено?

```javascript
class Counter {
  constructor() {
    this.count = 0;
  }

  increment() {
    this.count++;
  }
}

const counterOne = new Counter();
counterOne.increment();
counterOne.increment();

const counterTwo = counterOne;
counterTwo.increment();

console.log(counterOne.count);
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Присвоєння Об'єктів:** Коли ви виконуєте `const counterTwo = counterOne;`, ви створюєте копію об'єкта `counterOne` чи лише нове посилання на той самий об'єкт?
2.  **Про Посилання:** Після присвоєння, скільки всього об'єктів `Counter` існує в пам'яті?
3.  **Про Спільний Стан:** Якщо `counterOne` і `counterTwo` вказують на один і той самий об'єкт, чи вплине виклик `counterTwo.increment()` на `counterOne`?
4.  **Про Підрахунок:** Скільки *всього* разів був викликаний метод `increment()` на одному й тому ж об'єкті лічильника?