---
description: Возвращает натуральный логарифм $arg.
---

# math:log()

Возвращает натуральный логарифм `$arg`.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
log($arg as xs:double?) ➔  xs:double?
```

Аргументы:

`$arg`
: `xs:double?`
: Входной номер

**Результат:** `xs:double?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions/math`

## Заметки по реализации Saxon

Реализовано начиная с Saxon 9.4; доступен независимо от того, включен ли XPath 3.0. Saxon также (для совместимости) реализует функцию [math:log()](https://www.saxonica.com/html/documentation12/functions/exslt-math/log.html) в пространстве имен `http://exslt.org/math`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-math-log)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/math/log.html)
