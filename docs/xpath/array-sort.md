---
description: Возвращает массив, содержащий все элементы предоставленного массива, отсортированный в соответствии со значением ключа сортировки, предоставленного как функция, с использованием...
---

# array:sort()

Возвращает массив, содержащий все элементы предоставленного массива, отсортированный в соответствии со значением ключа сортировки, предоставленного как функция, с использованием предоставленного параметра сортировки.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
sort($array as array(*)) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

**Результат:** `array(*)`

```
sort($array as array(*), $collation as xs:string?) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$collation`
: `xs:string?`
: Свертка

**Результат:** `array(*)`

```
sort($array as array(*), $collation as xs:string?, $key as function(item()*) as xs:anyAtomicType*) ➔  array(*)
```

Аргументы:

`$array`
: `array(*)`
: Входной массив

`$collation`
: `xs:string?`
: Свертка

`$key`
: `function(item()*) as xs:anyAtomicType*`
: Ключ сортировки

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/array`

## Заметки по реализации Saxon

Доступен в Saxon-HE от Saxon 10; в Saxon-PE/EE с 9.7. Подпись изменена: добавлен аргумент `$collation` из версии 9.7.0.8.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-array-sort)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/array/sort.html)
