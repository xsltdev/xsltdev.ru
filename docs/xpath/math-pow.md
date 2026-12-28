---
description: Возвращает $arg1, возведённое в степень $arg2.
---

# math:pow()

Возвращает `$arg1`, возведённое в степень `$arg2`.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
pow($arg1 as xs:double?, $arg2 as xs:numeric) ➔  xs:double
```

Аргументы:

`$arg1`
: `xs:double?`
: Входной номер

`$arg2`
: `xs:numeric`
: Степень, до которой нужно возвести число

**Результат:** `xs:double`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/math`

## Заметки по реализации Saxon

Реализовано начиная с Saxon 9.4; доступен независимо от того, включен ли XPath 3.0.

Saxon также (для совместимости) реализует функцию [math:power()](https://www.saxonica.com/html/documentation12/functions/exslt-math/power.html) в пространстве имен `http://exslt.org/math`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-math-pow)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/math/pow.html)
