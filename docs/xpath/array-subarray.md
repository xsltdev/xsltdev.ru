---
description: Возвращает массив, содержащий все элементы предоставленного массива, начиная с указанной позиции, до указанной длины.
---

# array:subarray()

Возвращает массив, содержащий все элементы предоставленного массива, начиная с указанной позиции, до указанной длины.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
subarray($array as array(*), $start as xs:integer) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$start`
: `xs:integer`
: Исходное положение

**Результат:** `array(*)`

```
subarray($array as array(*), $start as xs:integer, $length as xs:integer) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$start`
: `xs:integer`
: Исходное положение

`$length`
: `xs:integer`
: Указанная длина

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-subarray)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/subarray.html)
