---
description: "Возвращает последовательность значений xs:anyURI, представляющих URI в коллекции URI (либо коллекции по умолчанию, либо именованной коллекции)."
---

# uri-collection()

Возвращает последовательность значений `xs:anyURI`, представляющих URI в коллекции URI (либо коллекции по умолчанию, либо именованной коллекции).

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
uri-collection() ➔  xs:anyURI*
```

Аргументы отсутствуют.

**Результат:** `xs:anyURI*`

```
uri-collection($arg as xs:string?) ➔  xs:anyURI*
```

Аргументы:

`$arg`
: `xs:string?`
: URI коллекции

**Результат:** `xs:anyURI*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.3.

Механизмы интерпретации URI коллекции по существу такие же, как и для функции [collection()](collection.md), за исключением того, что `CollectionFinder` (если она используется) должна возвращать URI, а не возвращать проанализированные узлы документа или другие элементы коллекции напрямую. Для получения дополнительной информации см. [Коллекции](https://www.saxonica.com/html/documentation12/sourcedocs/collections).

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-uri-collection)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/uri-collection.html)
