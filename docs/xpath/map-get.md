---
description: Получает запись с карты. Возвращает значение, связанное с данным ключом, если он присутствует, или пустую последовательность в противном случае.
---

# map:get()

Получает запись с карты. Возвращает значение, связанное с данным ключом, если он присутствует, или пустую последовательность в противном случае.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Начиная с Saxon 9.7, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
get($map as map(*), $key as xs:anyAtomicType) ➔  item()*
```

Аргументы:

`$map`
: `map(*)`
: Входная карта

`$key`
: `xs:anyAtomicType`
: Возможный ключ

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/map`

## Заметки по реализации Saxon

Доступно, как определено в XSLT 3.0, начиная с Saxon 9.4; в XSLT, XPath и XQuery независимо от того, доступна ли версия 3.0.

Версия XPath 3.1 реализована начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-map-get)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-map-get)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/map/get.html)
