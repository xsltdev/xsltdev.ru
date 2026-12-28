---
description: Возвращает массив, содержащий те элементы $array, для которых $function возвращает true.
---

# array:filter()

Возвращает массив, содержащий те элементы `$array`, для которых `$function` возвращает true.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
filter($array as array(*), $function as function(item()*) as xs:boolean) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$function`
: `function(item()*) as xs:boolean`
: Функция, используемая для фильтрации входного массива

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступен в Saxon-HE от Saxon 10; в Saxon-PE/EE с 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-filter)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/filter.html)
