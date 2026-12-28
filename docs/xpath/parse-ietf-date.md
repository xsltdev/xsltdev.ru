---
description: "Анализирует строку, содержащую дату и время в формате IETF, возвращая соответствующее значение xs:dateTime."
---

# parse-ietf-date()

Анализирует строку, содержащую дату и время в формате IETF, возвращая соответствующее значение `xs:dateTime`.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
parse-ietf-date($value as xs:string?) ➔  xs:dateTime?
```

Аргументы:

`$value`
: `xs:string?`
: Входная строка

**Результат:** `xs:dateTime?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-parse-ietf-date)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/parse-ietf-date.html)
