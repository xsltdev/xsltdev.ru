---
description: Извлекает компонент URI пространства имен из значения QName.
---

# namespace-uri-from-QName()

Извлекает компонент URI пространства имен из значения QName.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
namespace-uri-from-QName($arg as xs:QName?) ➔  xs:anyURI?
```

Аргументы:

`$arg`
: `xs:QName?`
: Значение QName, для которого требуется компонент URI.

**Результат:** `xs:anyURI?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-namespace-uri-from-QName)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/namespace-uri-from-QName.html)
