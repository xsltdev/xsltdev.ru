---
description: Находит позиции элементов в последовательности, соответствующих второму аргументу.
---

# index-of()

Находит позиции элементов в последовательности, соответствующих второму аргументу.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
index-of($seq as xs:anyAtomicType*, $search as xs:anyAtomicType) ➔  xs:integer*
```

Аргументы:

`$seq`
: `xs:anyAtomicType*`
: Искомая последовательность

`$search`
: `xs:anyAtomicType`
: Искомая ценность

**Результат:** `xs:integer*`

```
index-of($seq as xs:anyAtomicType*, $search as xs:anyAtomicType, $collation as xs:string) ➔  xs:integer*
```

Аргументы:

`$seq`
: `xs:anyAtomicType*`
: Искомая последовательность

`$search`
: `xs:anyAtomicType`
: Искомая ценность

`$collation`
: `xs:string`
: Параметры сортировки, которые будут использоваться для сравнения строк

**Результат:** `xs:integer*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-index-of)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/index-of.html)
