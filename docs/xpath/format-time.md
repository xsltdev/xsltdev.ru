---
description: Форматирует значение времени.
---

# format-time()

Форматирует значение времени.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
format-time($value as xs:time?, $picture as xs:string) ➔  xs:string?
```

Аргументы:

`$value`
: `xs:time?`
: Значение xs:time, которое нужно отформатировать.

`$picture`
: `xs:string`
: Изображение, показывающее, как должно отображаться время

**Результат:** `xs:string?`

```
format-time($value as xs:time?, $picture as xs:string, $language as xs:string?, $calendar as xs:string?, $place as xs:string?) ➔  xs:string?
```

Аргументы:

`$value`
: `xs:time?`
: Значение xs:time, которое нужно отформатировать.

`$picture`
: `xs:string`
: Изображение, показывающее, как должно отображаться время

`$language`
: `xs:string?`
: Язык вывода

`$calendar`
: `xs:string?`
: Календарь для выхода

`$place`
: `xs:string?`
: Страна или часовой пояс Олсена, где произошло событие.

**Результат:** `xs:string?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

См. `format-dateTime()`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-format-time)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/format-time.html)

## См. также

-   [fn:format-dateTime()](format-datetime.md)
