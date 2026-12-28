---
description: "Возвращает имена пространств имен, находящихся в области действия элемента. За исключением безымянного пространства имен, которое представлено строкой \"\", имена будут иметь тип..."
---

# in-scope-prefixes()

Возвращает имена пространств имен, находящихся в области действия элемента. За исключением безымянного пространства имен, которое представлено строкой `""`, имена будут иметь тип `xs:NCName`.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
in-scope-prefixes($element as element()) ➔  xs:string*
```

Аргументы:

`$element`
: `element()`
: Узел элемента, префиксы пространства имен которого являются обязательными.

**Результат:** `xs:string*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-in-scope-prefixes)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/in-scope-prefixes.html)
