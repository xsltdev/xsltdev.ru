---
description: Округляет числовое значение до ближайшего целого числа, округляя x,5 в сторону ближайшего четного числа.
---

# round-half-to-even()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
round-half-to-even($arg as xs:numeric?) ➔  xs:numeric?
```

Округляет числовое значение до ближайшего целого числа, округляя x,5 в сторону ближайшего четного числа.

Аргументы:

`$arg`
: `xs:numeric?`
: Значение, которое необходимо округлить до ближайшего целого числа

**Результат:** `xs:numeric?`

```
round-half-to-even($arg as xs:numeric?, $precision as xs:integer) ➔  xs:numeric?
```

Округляет числовое значение до ближайшего числа, кратного десяти, в минус `$precision` степени, округляя x,5 в сторону положительной бесконечности.

Аргументы:

`$arg`
: `xs:numeric?`
: Значение, которое необходимо округлить до заданного количества десятичных знаков.

`$precision`
: `xs:integer`
: Необходимое количество десятичных знаков

**Результат:** `xs:numeric?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-round-half-to-even)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/round-half-to-even.html)
