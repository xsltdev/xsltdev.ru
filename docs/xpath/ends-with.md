---
description: Возвращает true, если первая строка заканчивается второй строкой.
---

# ends-with()

Возвращает true, если первая строка заканчивается второй строкой.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
ends-with($arg1 as xs:string?, $arg2 as xs:string?) ➔  xs:boolean
```

Аргументы:

`$arg1`
: `xs:string?`
: Содержащая строка

`$arg2`
: `xs:string?`
: Предполагаемый конец строки

**Результат:** `xs:boolean`

```
ends-with($arg1 as xs:string?, $arg2 as xs:string?, $collation as xs:string) ➔  xs:boolean
```

Аргументы:

`$arg1`
: `xs:string?`
: Содержащая строка

`$arg2`
: `xs:string?`
: Предполагаемый конец строки

`$collation`
: `xs:string`
: Параметры сортировки, которые будут использоваться для сравнения символов

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-ends-with)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/ends-with.html)
