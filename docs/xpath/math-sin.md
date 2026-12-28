---
description: Возвращает синус аргумента, выраженный в радианах.
---

# math:sin()

Возвращает синус аргумента, выраженный в радианах.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
sin($θ as xs:double?) ➔  xs:double?
```

Аргументы:

`$θ`
: `xs:double?`

**Результат:** `xs:double?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/math`

## Заметки по реализации Saxon

Реализовано начиная с Saxon 9.3; доступен независимо от того, включен ли XPath 3.0. Saxon также (для совместимости) реализует функцию [math:sin()](https://www.saxonica.com/html/documentation12/functions/exslt-math/sin.html) в пространстве имен `http://exslt.org/math`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-math-sin)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/math/sin.html)
