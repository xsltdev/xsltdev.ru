---
description: Возвращает значение в указанной позиции в предоставленном массиве (считая с 1).
---

# array:get()

Возвращает значение в указанной позиции в предоставленном массиве (считая с 1).

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
get($array as array(*), $position as xs:integer) ➔  item()*
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$position`
: `xs:integer`
: Указанная позиция

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-get)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/get.html)
