---
description: Возвращает массив, содержащий все элементы предоставленного массива плюс один дополнительный элемент в конце.
---

# array:append()

Возвращает массив, содержащий все элементы предоставленного массива плюс один дополнительный элемент в конце.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
append($array as array(*), $appendage as item()*) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$appendage`
: `item()*`
: Новый участник

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-append)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/append.html)
