---
description: Проверяет, присутствует ли конкретный ключ на карте. Возвращает true, если ключ-кандидат присутствует в карте, в противном случае — false.
---

# map:contains()

Проверяет, присутствует ли конкретный ключ на карте. Возвращает true, если ключ-кандидат присутствует в карте, в противном случае — false.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Начиная с Saxon 9.7, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
contains($map as map(*), $key as xs:anyAtomicType) ➔  xs:boolean
```

Аргументы:

`$map`
: `map(*)`
: Входная карта

`$key`
: `xs:anyAtomicType`
: Возможный ключ

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/map`

## Заметки по реализации Saxon

Доступно, как определено в XSLT 3.0, начиная с Saxon 9.4; в XSLT, XPath и XQuery независимо от того, доступна ли версия 3.0.

Версия XPath 3.1 реализована начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-map-contains)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-map-contains)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/map/contains.html)
