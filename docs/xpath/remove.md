---
description: Удаляет элемент в заданной позиции в последовательности.
---

# remove()

Удаляет элемент в заданной позиции в последовательности.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
remove($target as item()*, $position as xs:integer) ➔  item()*
```

Аргументы:

`$target`
: `item()*`
: Входная последовательность, из которой нужно удалить элемент

`$position`
: `xs:integer`
: Положение удаляемого элемента

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-remove)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/remove.html)
