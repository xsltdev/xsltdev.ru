---
description: Проверяет, содержит ли $arg ровно один элемент; завершается сбоем, если он пуст или содержит несколько элементов.
---

# exactly-one()

Проверяет, содержит ли `$arg` ровно один элемент; завершается сбоем, если он пуст или содержит несколько элементов.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
exactly-one($arg as item()*) ➔  item()
```

Аргументы:

`$arg`
: `item()*`
: Последовательность, которую необходимо протестировать

**Результат:** `item()`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-exactly-one)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/exactly-one.html)
