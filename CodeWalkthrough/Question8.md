### ПИТАННЯ 8. Що буде виведено?

```javascript
class Chameleon {
  static colorChange(newColor) {
    this.newColor = newColor;
    return this.newColor;
  }

  constructor({ newColor = 'green' } = {}) {
    this.newColor = newColor;
  }
}

const freddie = new Chameleon({ newColor: 'purple' });
console.log(freddie.colorChange('orange'));
```

-----

## 🇺🇦 Фактичний Вивід

Вивід буде:

```
TypeError: freddie.colorChange is not a function
```

-----

## 💡 Покроковий Розбір (Code Walkthrough)

Це детальний аналіз виконання коду, призначений для початківців.

1.  **Пояснення Концепції 1: Статичні методи класів (**Static Methods**):** Ключове слово `static` визначає статичний метод для класу. Статичні методи не прив'язані до конкретного екземпляра (об'єкта) класу. Вони викликаються безпосередньо на самому класі. У нашому прикладі `colorChange` є статичним методом класу `Chameleon`.

2.  **Пояснення Концепції 2: Екземпляри класів (**Class Instances**):** Коли ми використовуємо `new Chameleon(...)`, ми створюємо новий об'єкт, який є *екземпляром* класу `Chameleon`. Змінна `freddie` зберігає цей екземпляр. Екземпляри успадковують методи, визначені в `constructor` та на прототипі класу, але вони *не* мають прямого доступу до статичних методів.

3.  **Висновок:** Код намагається викликати метод `colorChange` на екземплярі `freddie` (`freddie.colorChange('orange')`). Однак, оскільки `colorChange` є статичним методом, він існує тільки на самому класі `Chameleon` (тобто, `Chameleon.colorChange(...)` був би правильним викликом). Спроба викликати його на екземплярі, у якого цього методу немає, призводить до помилки `TypeError`, оскільки `freddie.colorChange` має значення `undefined`.

-----

## 📚 Що почитати для поглиблення

Ось ключові концепції, які варто вивчити детальніше.

1.  **Статичні методи в класах:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/static) | [JavaScript.info](https://uk.javascript.info/static-properties-methods)
2.  **Класи в JavaScript:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)