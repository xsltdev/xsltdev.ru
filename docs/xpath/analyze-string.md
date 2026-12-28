---
description: Анализирует строку с использованием регулярного выражения, возвращая структуру XML, которая определяет, какие части входной строки соответствуют или не соответствуют регулярному...
---

# analyze-string()

Анализирует строку с использованием регулярного выражения, возвращая структуру XML, которая определяет, какие части входной строки соответствуют или не соответствуют регулярному выражению, а в случае совпадающих подстрок — какие подстроки соответствуют каждой группе захвата в регулярном выражении.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
analyze-string($input as xs:string?, $pattern as xs:string) ➔  element(fn:analyze-string-result)
```

Аргументы:

`$input`
: `xs:string?`
: Входная строка

`$pattern`
: `xs:string`
: Регулярное выражение

**Результат:** `element(fn:analyze-string-result)`

```
analyze-string($input as xs:string?, $pattern as xs:string, $flags as xs:string) ➔  element(fn:analyze-string-result)
```

Аргументы:

`$input`
: `xs:string?`
: Входная строка

`$pattern`
: `xs:string`
: Регулярное выражение

`$flags`
: `xs:string`
: Флаги, управляющие интерпретацией регулярного выражения

**Результат:** `element(fn:analyze-string-result)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.3.

Saxon поддерживает расширенный синтаксис аргумента flags: подробности см. в функции `fn:matches`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-analyze-string)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/analyze-string.html)

## См. также

-   [fn:matches()](matches.md)
