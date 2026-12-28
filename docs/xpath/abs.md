---
description: Возвращает абсолютное значение данного числа. Возвращает тот же тип, что и предоставленный аргумент.
---

# abs()

Возвращает абсолютное значение данного числа. Возвращает тот же тип, что и предоставленный аргумент.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
abs($arg as xs:numeric?) ➔  xs:numeric?
```

Аргументы:

`$arg`
: `xs:numeric?`
: Входное значение

**Результат:** `xs:numeric?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon также (для совместимости) реализует функцию [math:abs()](https://www.saxonica.com/html/documentation12/functions/exslt-math/abs.html) в пространстве имен `http://exslt.org/math`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-abs)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/abs.html)
