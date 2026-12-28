---
description: Возвращает URI пространства имен, соответствующий заданному префиксу, используя пространства имен, находящиеся в области действия данного элемента.
---

# namespace-uri-for-prefix()

Возвращает URI пространства имен, соответствующий заданному префиксу, используя пространства имен, находящиеся в области действия данного элемента.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
namespace-uri-for-prefix($prefix as xs:string?, $element as element()) ➔  xs:anyURI?
```

Аргументы:

`$prefix`
: `xs:string?`
: Поставляемый префикс

`$element`
: `element()`
: Узел элемента, пространства имен которого подлежат проверке.

**Результат:** `xs:anyURI?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-namespace-uri-for-prefix)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/namespace-uri-for-prefix.html)
