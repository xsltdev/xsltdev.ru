---
description: Возвращает первый член массива, то есть $array(1).
---

# array:head()

Возвращает первый член массива, то есть `$array(1)`.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
head($array as array(*)) ➔  item()*
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-head)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/head.html)
