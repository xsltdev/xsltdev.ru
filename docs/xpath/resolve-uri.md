---
description: Разрешает относительный URI по базовому URI из статического контекста.
---

# resolve-uri()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
resolve-uri($relative as xs:string?) ➔  xs:anyURI?
```

Разрешает относительный URI по базовому URI из статического контекста.

Аргументы:

`$relative`
: `xs:string?`
: Относительная ссылка URI, которая должна быть сопоставлена ​​со статическим базовым URI из контекста.

**Результат:** `xs:anyURI?`

```
resolve-uri($relative as xs:string?, $base as xs:string) ➔  xs:anyURI?
```

Разрешает относительный URI по указанному базовому URI.

Аргументы:

`$relative`
: `xs:string?`
: Относительная ссылка URI, которая должна быть сопоставлена ​​с указанным базовым URI.

`$base`
: `xs:string`
: Базовый URI, используемый для разрешения относительной ссылки.

**Результат:** `xs:anyURI?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализация Saxon распознает схему URI «jar:file:», первоначально определенную Sun, которая никогда не была официально зарегистрирована и не соответствует RFC 2396. Технически, поскольку это незаконные URI, их принятие является несовместимым, но Saxon делает это в интересах удобства использования.

Однако Saxon НЕ принимает имена файлов Windows в качестве URI.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-resolve-uri)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/resolve-uri.html)
