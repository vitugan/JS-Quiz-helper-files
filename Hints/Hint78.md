### ПИТАННЯ 78. Що буде виведено?

```javascript
const add = () => {
  const cache = {};
  return num => {
    if (num in cache) {
      return `From cache! ${cache[num]}`;
    } else {
      const result = num + 10;
      cache[num] = result;
      return `Calculated! ${result}`;
    }
  };
};

const addFunction = add();
console.log(addFunction(10));
console.log(addFunction(10));
console.log(addFunction(5 * 2));
```

-----

## 🎯 Підказки для роздумів

Ось кілька питань, які допоможуть вам зрозуміти, що відбувається. Відповідати на них потрібно самостійно, не шукаючи рішення.

1.  **Про Область Видимості/this:** Що таке "замикання" (closure)? Чи має функція, яку повернула `add`, доступ до змінної `cache`?
2.  **Про Порядок Виконання:** Що відбувається з об'єктом `cache` між різними викликами `addFunction`? Він створюється заново чи залишається тим самим?
3.  **Про Порядок Виконання:** Що станеться під час першого виклику `addFunction(10)`? Який блок коду виконається, `if` чи `else`?
4.  **Про Порядок Виконання:** Що станеться під час другого виклику `addFunction(10)`? А під час виклику `addFunction(5 * 2)`?
