---
description: Проверяет, содержит ли $srcval один или несколько элементов; терпит неудачу, если это пустая последовательность.
---

# one-or-more()

Проверяет, содержит ли `$srcval` один или несколько элементов; терпит неудачу, если это пустая последовательность.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
one-or-more($arg as item()*) ➔  item()+
```

Аргументы:

`$arg`
: `item()*`
: Последовательность, которую необходимо протестировать

**Результат:** `item()+`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-one-or-more)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/one-or-more.html)
