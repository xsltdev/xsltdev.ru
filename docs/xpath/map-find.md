---
description: Ищет в предоставленной входной последовательности (и любых содержащихся в ней картах и ​​массивах) запись карты с предоставленным ключом и возвращает массив, содержащий соответс...
---

# map:find()

Ищет в предоставленной входной последовательности (и любых содержащихся в ней картах и ​​массивах) запись карты с предоставленным ключом и возвращает массив, содержащий соответствующие значения.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
find($input as item()*, $key as xs:anyAtomicType) ➔  array(*)
```

Аргументы:

`$input`
: `item()*`
: Входная последовательность

`$key`
: `xs:anyAtomicType`
: Ключ

**Результат:** `array(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/map`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.0.10.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-map-find)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-map-find)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/map/find.html)
