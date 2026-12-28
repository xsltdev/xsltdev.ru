---
description: Возвращает значение dateTime, эквивалентное исходному dateTime, но скорректированное с учетом неявного часового пояса.
---

# adjust-dateTime-to-timezone()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
adjust-dateTime-to-timezone($arg as xs:dateTime?) ➔  xs:dateTime
```

Возвращает значение dateTime, эквивалентное исходному dateTime, но скорректированное с учетом неявного часового пояса.

Аргументы:

`$arg`
: `xs:dateTime?`
: Дата/время ввода

**Результат:** `xs:dateTime`

```
adjust-dateTime-to-timezone($arg as xs:dateTime?, $timezone as xs:dayTimeDuration?) ➔  xs:dateTime
```

Возвращает значение dateTime, эквивалентное исходному dateTime, но скорректированное для другого указанного часового пояса.

Аргументы:

`$arg`
: `xs:dateTime?`
: Дата/время ввода

`$timezone`
: `xs:dayTimeDuration?`
: Новый часовой пояс в виде смещения от UTC или () для отсутствия часового пояса.

**Результат:** `xs:dateTime`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-adjust-dateTime-to-timezone)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/adjust-dateTime-to-timezone.html)
