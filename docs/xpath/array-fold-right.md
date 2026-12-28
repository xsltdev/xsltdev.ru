---
description: Вычисляет предоставленную функцию совокупно по последовательным значениям предоставленного массива.
---

# array:fold-right()

Вычисляет предоставленную функцию совокупно по последовательным значениям предоставленного массива.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
fold-right($array as array(*), $zero as item()*, $function as function(item()*, item()*) as item()*) ➔  item()*
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$zero`
: `item()*`
: Ноль для функции

`$function`
: `function(item()*, item()*) as item()*`
: Функция, которая будет применена к каждому члену входного массива

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступен в Saxon-HE от Saxon 10; в Saxon-PE/EE с 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-fold-right)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/fold-right.html)
