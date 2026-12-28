---
description: "Применяет соглашение об экранировании %HH к URI, экранируя только запрещенные символы (но не зарезервированные символы, такие как «/» и «:»)."
---

# iri-to-uri()

Применяет соглашение об экранировании %HH к URI, экранируя только запрещенные символы (но не зарезервированные символы, такие как «/» и «:»).

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
iri-to-uri($iri as xs:string?) ➔  xs:string
```

Аргументы:

`$iri`
: `xs:string?`
: Предоставленный IRI, который будет экранирован для формирования действительного URI.

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-iri-to-uri)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/iri-to-uri.html)
