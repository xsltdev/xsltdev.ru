---
description: Заменяет последовательности символов в строке, соответствующие заданному регулярному выражению.
---

# replace()

Заменяет последовательности символов в строке, соответствующие заданному регулярному выражению.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
replace($input as xs:string?, $pattern as xs:string, $replacement as xs:string) ➔  xs:string
```

Аргументы:

`$input`
: `xs:string?`
: Входная строка, части которой необходимо заменить

`$pattern`
: `xs:string`
: Регулярное выражение, соответствующее частям строки, которые необходимо заменить.

`$replacement`
: `xs:string`
: Строка замены

**Результат:** `xs:string`

```
replace($input as xs:string?, $pattern as xs:string, $replacement as xs:string, $flags as xs:string) ➔  xs:string
```

Аргументы:

`$input`
: `xs:string?`
: Входная строка, части которой необходимо заменить

`$pattern`
: `xs:string`
: Регулярное выражение, соответствующее частям строки, которые необходимо заменить.

`$replacement`
: `xs:string`
: Строка замены

`$flags`
: `xs:string`
: Флаги, управляющие интерпретацией регулярного выражения.

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

В Saxon 9.3 представлена ​​поддержка флага `q` и улучшений регулярных выражений XPath 3.0 при условии, что XPath 3.0 включен.

Saxon поддерживает расширенный синтаксис аргумента flags: подробности см. в функции [matches()](matches.md).

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-replace)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/replace.html)

## См. также

-   [fn:matches()](matches.md)
