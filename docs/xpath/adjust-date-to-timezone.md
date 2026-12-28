---
description: Возвращает значение даты, эквивалентное исходной дате, но скорректированное с учетом неявного часового пояса.
---

# adjust-date-to-timezone()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
adjust-date-to-timezone($arg as xs:date?) ➔  xs:date?
```

Возвращает значение даты, эквивалентное исходной дате, но скорректированное с учетом неявного часового пояса.

Аргументы:

`$arg`
: `xs:date?`
: Дата ввода

**Результат:** `xs:date?`

```
adjust-date-to-timezone($arg as xs:date?, $timezone as xs:dayTimeDuration?) ➔  xs:date?
```

Возвращает значение даты, эквивалентное исходной дате, но скорректированное с учетом другого указанного часового пояса.

Аргументы:

`$arg`
: `xs:date?`
: Дата ввода

`$timezone`
: `xs:dayTimeDuration?`
: Новый часовой пояс в виде смещения от UTC или () для отсутствия часового пояса.

**Результат:** `xs:date?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-adjust-date-to-timezone)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/adjust-date-to-timezone.html)
