---
description: Возвращает неявный часовой пояс.
---

# implicit-timezone()

Возвращает неявный часовой пояс.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
implicit-timezone() ➔  xs:dayTimeDuration
```

Аргументы отсутствуют.

**Результат:** `xs:dayTimeDuration`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Неявный часовой пояс в Saxon всегда совпадает с компонентом часового пояса значения, возвращаемого [current-dateTime()](current-datetime.md).

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-implicit-timezone)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/implicit-timezone.html)
