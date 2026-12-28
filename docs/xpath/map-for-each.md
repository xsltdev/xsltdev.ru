---
description: Обрабатывает каждую пару ключ/значение на карте, применяя заданную функцию, возвращая результаты в виде последовательности в непредсказуемом порядке.
---

# map:for-each()

Обрабатывает каждую пару ключ/значение на карте, применяя заданную функцию, возвращая результаты в виде последовательности в непредсказуемом порядке.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.6. Доступно для всех платформ._

## Синтаксис

```
for-each($map as map(*), $action as function($key as xs:anyAtomicType, $value as item()*)) ➔  item()*
```

Аргументы:

`$map`
: `map(*)`
: Входная карта

`$action`
: `function($key as xs:anyAtomicType, $value as item()*)`
: Функция, которую необходимо применить

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/map`

## Заметки по реализации Saxon

Доступен в Saxon-HE от Saxon 10; в Saxon-PE/EE с 9.6.

Доступна, как определено в XSLT 3.0, начиная с Saxon 9.6, заменяя ранее доступную функцию `map:for-each-entry` (которая была доступна начиная с Saxon 9.4). Доступно в XSLT, XPath и XQuery независимо от того, доступна ли версия 3.0.

Версия XPath 3.1 реализована начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-map-for-each)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-map-for-each)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/map/for-each.html)
