---
description: "Применяет соглашение об экранировании %HH к URI в соответствии с правилами спецификации HTML: то есть символы, отличные от ASCII, экранируются, но все символы ASCII, включая про..."
---

# escape-html-uri()

Применяет соглашение об экранировании %HH к URI в соответствии с правилами спецификации HTML: то есть символы, отличные от ASCII, экранируются, но все символы ASCII, включая пробелы, остаются неизменными.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
escape-html-uri($uri as xs:string?) ➔  xs:string
```

Аргументы:

`$uri`
: `xs:string?`
: Uri, который нужно экранировать

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-escape-html-uri)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/escape-html-uri.html)
