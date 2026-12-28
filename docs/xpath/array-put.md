---
description: Возвращает массив, содержащий все элементы предоставленного массива, за исключением одного члена, который заменяется новым значением.
---

# array:put()

Возвращает массив, содержащий все элементы предоставленного массива, за исключением одного члена, который заменяется новым значением.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
put($array as array(*), $position as xs:integer, $member as item()*) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$position`
: `xs:integer`
: Должность заменяемого члена

`$member`
: `item()*`
: Новый участник

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.0.6.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-put)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/put.html)
