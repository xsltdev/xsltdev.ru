---
description: Эквивалентно вызову unparsed-text() и разделению результата по границам новой строки.
---

# unparsed-text-lines()

Эквивалентно вызову [unparsed-text()](unparsed-text.md) и разделению результата по границам новой строки.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
unparsed-text-lines($href as xs:string?) ➔  xs:string*
```

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях._

Аргументы:

`$href`
: `xs:string?`
: URI текстового файла, который нужно прочитать.

**Результат:** `xs:string*`

```
unparsed-text-lines($href as xs:string?, $encoding as xs:string) ➔  xs:string*
```

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях._

Аргументы:

`$href`
: `xs:string?`
: URI текстового файла, который нужно прочитать.

`$encoding`
: `xs:string`
: Кодировка, которую следует принять для текстового файла

**Результат:** `xs:string*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.4 при условии, что XPath 3.0 включен.

Реализация Saxon по умолчанию не детерминирована: если функция вызывается дважды с одним и тем же аргументом, она дважды прочитает внешний файл и может вернуть разные результаты, если он изменился. Если требуются стабильные результаты, этого можно добиться (начиная с версии 9.8), установив свойство конфигурации [STABLE_UNPARSED_TEXT](https://www.saxonica.com/html/documentation12/configuration/config-features.html#STABLE_UNPARSED_TEXT). Это делает функцию гораздо менее эффективной, поскольку весь файл приходится считывать в память и сохранять в памяти на случай, если тот же файл будет прочитан снова.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-unparsed-text-lines)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/unparsed-text-lines.html)
