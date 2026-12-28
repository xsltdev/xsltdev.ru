---
description: Определяет, содержит ли какая-либо из предоставленных строк, маркированных по границам пробелов, предоставленный токен в соответствии с правилами предоставленного сопоставления.
---

# contains-token()

Определяет, содержит ли какая-либо из предоставленных строк, маркированных по границам пробелов, предоставленный токен в соответствии с правилами предоставленного сопоставления.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
contains-token($input as xs:string*, $token as xs:string) ➔  xs:boolean
```

Аргументы:

`$input`
: `xs:string*`
: Входная строка

`$token`
: `xs:string`
: Токен

**Результат:** `xs:boolean`

```
contains-token($input as xs:string*, $token as xs:string, $collation as xs:string) ➔  xs:boolean
```

Аргументы:

`$input`
: `xs:string*`
: Входная строка

`$token`
: `xs:string`
: Токен

`$collation`
: `xs:string`
: Свертка

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-contains-token)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/contains-token.html)
