---
description: Форматирует дату, используя формат, управляемый строкой изображения. Результат эквивалентен форме функции с пятью аргументами, где третий, четвертый и пятый аргументы имеют пуст...
---

# format-date()

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
format-date($value as xs:date?, $picture as xs:string) ➔  xs:string?
```

Форматирует дату, используя формат, управляемый строкой изображения. Результат эквивалентен форме функции с пятью аргументами, где третий, четвертый и пятый аргументы имеют пустую последовательность.

Аргументы:

`$value`
: `xs:date?`
: Дата для форматирования

`$picture`
: `xs:string`
: Изображение, показывающее, как форматировать дату

**Результат:** `xs:string?`

```
format-date($value as xs:date?, $picture as xs:string, $language as xs:string?, $calendar as xs:string?, $place as xs:string?) ➔  xs:string?
```

Форматирует дату, используя формат, управляемый строкой изображения.

Аргументы:

`$value`
: `xs:date?`
: Дата для форматирования

`$picture`
: `xs:string`
: Изображение, показывающее, как форматировать дату

`$language`
: `xs:string?`
: Язык вывода

`$calendar`
: `xs:string?`
: Календарь для выхода

`$place`
: `xs:string?`
: Страна или часовой пояс Олсона, связанный с событием.

**Результат:** `xs:string?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

См. `format-dateTime`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-format-date)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/format-date.html)

## См. также

-   [fn:format-dateTime()](format-datetime.md)
