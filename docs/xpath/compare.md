---
description: Сравнивает две строки, используя параметры сортировки по умолчанию.
---

# compare()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
compare($comparand1 as xs:string?, $comparand2 as xs:string?) ➔  xs:integer?
```

Сравнивает две строки, используя параметры сортировки по умолчанию.

Аргументы:

`$comparand1`
: `xs:string?`
: Первая строка для сравнения

`$comparand2`
: `xs:string?`
: Вторая строка для сравнения

**Результат:** `xs:integer?`

```
compare($comparand1 as xs:string?, $comparand2 as xs:string?, $collation as xs:string) ➔  xs:integer?
```

Сравнивает две строки, используя указанные параметры сортировки.

Аргументы:

`$comparand1`
: `xs:string?`
: Первая строка для сравнения

`$comparand2`
: `xs:string?`
: Вторая строка для сравнения

`$collation`
: `xs:string`
: Параметры сортировки, которые будут использоваться для сравнения

**Результат:** `xs:integer?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-compare)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/compare.html)
