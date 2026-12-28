---
description: Форматирует целое число в соответствии с заданной строкой изображения, используя соглашения данного естественного языка, если они указаны.
---

# format-integer()

Форматирует целое число в соответствии с заданной строкой изображения, используя соглашения данного естественного языка, если они указаны.

Подробности о локализации см. в разделе [Форматирование чисел](https://www.saxonica.com/html/documentation12/localization/number-formatting.html).

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
format-integer($value as xs:integer?, $picture as xs:string) ➔  xs:string
```

Аргументы:

`$value`
: `xs:integer?`
: Целое число для форматирования

`$picture`
: `xs:string`
: Изображение, показывающее, как должно быть отформатировано целое число.

**Результат:** `xs:string`

```
format-integer($value as xs:integer?, $picture as xs:string, $language as xs:string) ➔  xs:string
```

Аргументы:

`$value`
: `xs:integer?`
: Целое число для форматирования

`$picture`
: `xs:string`
: Изображение, показывающее, как должно быть отформатировано целое число.

`$language`
: `xs:string`
: Язык, используемый для вывода

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.3 при условии, что XPath 3.0 включен.

Возможности локализации расширены (немного) в Saxon 12.0.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-format-integer)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/format-integer.html)
