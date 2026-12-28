---
description: Проверяет, содержит ли данная последовательность ноль или один элемент; завершается сбоем, если он содержит несколько элементов.
---

# zero-or-one()

Проверяет, содержит ли данная последовательность ноль или один элемент; завершается сбоем, если он содержит несколько элементов.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
zero-or-one($arg as item()*) ➔  item()?
```

Аргументы:

`$arg`
: `item()*`
: Входная последовательность, подлежащая тестированию

**Результат:** `item()?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-zero-or-one)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/zero-or-one.html)
