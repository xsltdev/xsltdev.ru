---
description: Возвращает массив, содержащий все элементы предоставленного массива, за исключением элементов в указанных позициях.
---

# array:remove()

Возвращает массив, содержащий все элементы предоставленного массива, за исключением элементов в указанных позициях.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
remove($array as array(*), $positions as xs:integer*) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$positions`
: `xs:integer*`
: Должности членов, подлежащих отстранению

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

Начиная с версии 9.7.0.6 поведение изменилось (после изменения спецификации W3C), чтобы разрешить удаление нескольких элементов за один вызов.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-remove)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/remove.html)
