---
description: Возвращает количество записей (пар ключ/значение) в предоставленной карте.
---

# map:size()

Возвращает количество записей (пар ключ/значение) в предоставленной карте.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Начиная с Saxon 9.7, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
size($input as map(*)) ➔  xs:integer
```

Аргументы:

`$input`
: `map(*)`
: Входная карта

**Результат:** `xs:integer`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/map`

## Заметки по реализации Saxon

Доступно, как определено в XSLT 3.0, начиная с Saxon 9.6; в XSLT, XPath и XQuery независимо от того, доступна ли версия 3.0.

Версия XPath 3.1 реализована начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-map-size)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-map-size)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/map/size.html)
