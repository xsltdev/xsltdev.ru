---
description: Расширяет лексическое QName, используя пространства имен в области видимости данного элемента.
---

# resolve-QName()

Расширяет лексическое QName, используя пространства имен в области видимости данного элемента.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
resolve-QName($qname as xs:string?, $element as element()) ➔  xs:QName?
```

Аргументы:

`$qname`
: `xs:string?`
: Лексическое имя QName, которое необходимо расширить

`$element`
: `element()`
: Элемент, чьи пространства имен в области видимости определяют, как расширяется QName.

**Результат:** `xs:QName?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-resolve-QName)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/resolve-QName.html)
