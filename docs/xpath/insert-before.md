---
description: Вставьте элемент в последовательность.
---

# insert-before()

Вставьте элемент в последовательность.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
insert-before($target as item()*, $position as xs:integer, $inserts as item()*) ➔  item()*
```

Аргументы:

`$target`
: `item()*`
: Последовательность ввода, в которую вставляются новые значения

`$position`
: `xs:integer`
: Позиция элемента, перед которым вставляются новые значения.

`$inserts`
: `item()*`
: Значения, которые нужно вставить в последовательность

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-insert-before)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/insert-before.html)
