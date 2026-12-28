---
description: Возвращает значение времени, эквивалентное исходному времени, но скорректированное с учетом неявного часового пояса.
---

# adjust-time-to-timezone()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
adjust-time-to-timezone($arg as xs:time?) ➔  xs:time?
```

Возвращает значение времени, эквивалентное исходному времени, но скорректированное с учетом неявного часового пояса.

Аргументы:

`$arg`
: `xs:time?`
: Время ввода

**Результат:** `xs:time?`

```
adjust-time-to-timezone($arg as xs:time?, $timezone as xs:dayTimeDuration?) ➔  xs:time?
```

Возвращает значение времени, эквивалентное исходному времени, но скорректированное с учетом другого указанного часового пояса.

Аргументы:

`$arg`
: `xs:time?`
: Время ввода

`$timezone`
: `xs:dayTimeDuration?`
: Новый часовой пояс в виде смещения от UTC или () для отсутствия часового пояса.

**Результат:** `xs:time?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-adjust-time-to-timezone)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/adjust-time-to-timezone.html)
