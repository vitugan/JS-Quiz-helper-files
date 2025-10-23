### ПИТАННЯ 94. Що буде виведено?

```javascript
function getItems(fruitList, ...args, favoriteFruit) {
  return [...fruitList, ...args, favoriteFruit]
}

getItems(["banana", "apple"], "pear", "orange");
```

- A: `["banana", "apple", "pear", "orange"]`
- B: `[["banana", "apple"], "pear", "orange"]`
- C: `["banana", "apple", ["pear"], "orange"]`
- D: `SyntaxError`

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
SyntaxError: Rest parameter must be last formal parameter
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це питання на знання синтаксичних правил залишкових параметрів.

1.  **Пояснення Концепції 1: Залишкові параметри (`...args`):** Синтаксис залишкових параметрів дозволяє представити нескінченну кількість аргументів у вигляді масиву. Він збирає *всі залишкові* (тобто ті, що не були присвоєні попереднім параметрам) аргументи в один масив.

2.  **Пояснення Концепції 2: Головне правило залишкових параметрів:** Через свою природу ("зібрати все інше") залишкові параметри **повинні завжди бути останнім параметром** в оголошенні функції. Не може бути жодних інших параметрів після `...args`, оскільки було б незрозуміло, які аргументи мають потрапити в `...args`, а які — в наступний параметр.

3.  **Аналіз коду:**
    -   Функція оголошена як `function getItems(fruitList, ...args, favoriteFruit)`. 
    -   Залишкові параметри `...args` знаходяться на другому місці, а після них іде ще один параметр `favoriteFruit`.
    -   Це прямо порушує синтаксичне правило JavaScript.

4.  **Висновок:** Оскільки код не відповідає синтаксису мови, рушій JavaScript навіть не почне його виконувати. Він одразу ж згенерує `SyntaxError` з повідомленням, що залишковий параметр має бути останнім.

    **Як це виправити?** Потрібно було розмістити `...args` в кінці:
    ```javascript
    function getItems(fruitList, favoriteFruit, ...args) { ... }
    ```

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Залишкові параметри (Rest parameters):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)
2.  **Синтаксичні помилки (SyntaxError):** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SyntaxError)
