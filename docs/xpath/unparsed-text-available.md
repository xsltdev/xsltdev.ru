---
description: Определяет, будет ли успешным соответствующий вызов unparsed-text() с теми же аргументами.
---

# unparsed-text-available()

Определяет, будет ли успешным соответствующий вызов [unparsed-text()](unparsed-text.md) с теми же аргументами.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
unparsed-text-available($href as xs:string?) ➔  xs:boolean
```

Аргументы:

`$href`
: `xs:string?`
: URI текстового файла, который нужно прочитать.

**Результат:** `xs:boolean`

```
unparsed-text-available($href as xs:string?, $encoding as xs:string) ➔  xs:boolean
```

Аргументы:

`$href`
: `xs:string?`
: URI текстового файла, который нужно прочитать.

`$encoding`
: `xs:string`
: Кодировка, которую следует принять для текстового файла

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализация Saxon по умолчанию не детерминирована: если функция вызывается дважды с одним и тем же аргументом, она дважды прочитает внешний файл и может вернуть разные результаты, если он изменился. Если требуются стабильные результаты, этого можно добиться (начиная с 9.8), установив параметр конфигурации `Feature.STABLE_UNPARSED_TEXT`.

Реализация по умолчанию неэффективна: если за вызовом `unparsed-text-available()` следует вызов `unparsed-text()` для чтения того же файла, файл будет прочитан дважды. Этого можно избежать, если установлена ​​опция [STABLE_UNPARSED_TEXT](https://www.saxonica.com/html/documentation12/configuration/config-features.html#STABLE_UNPARSED_TEXT), но за счет сохранения текста в памяти для всего запроса или преобразования.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-unparsed-text-available)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/unparsed-text-available.html)
