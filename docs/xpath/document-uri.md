---
description: Возвращает URI документа.
---

# document-uri()

Возвращает URI документа.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
document-uri() ➔  xs:anyURI?
```

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях._

Аргументы отсутствуют.

**Результат:** `xs:anyURI?`

```
document-uri($arg as node()?) ➔  xs:anyURI?
```

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях._

Аргументы:

`$arg`
: `node()?`
: Узел, для которого требуется URI документа.

**Результат:** `xs:anyURI?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-document-uri)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/document-uri.html)
