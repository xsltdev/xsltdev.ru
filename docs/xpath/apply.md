---
description: Выполняет динамический вызов функции со списком аргументов, представленным в виде массива.
---

# apply()

Выполняет динамический вызов функции со списком аргументов, представленным в виде массива.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
apply($function as function(*), $array as array(*)) ➔  item()*
```

Аргументы:

`$function`
: `function(*)`
: Функция, которую необходимо применить

`$array`
: `array(*)`
: Массив, члены которого будут использоваться в качестве аргументов функции.

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7. Доступно в Saxon-HE с 10.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-apply)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/apply.html)
