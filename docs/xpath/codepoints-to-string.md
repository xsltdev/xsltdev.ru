---
description: Преобразует последовательность целых чисел, представляющих символы Юникода, в соответствующую строку.
---

# codepoints-to-string()

Преобразует последовательность целых чисел, представляющих символы Юникода, в соответствующую строку.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
codepoints-to-string($arg as xs:integer*) ➔  xs:string
```

Аргументы:

`$arg`
: `xs:integer*`
: Последовательность значений кодовых точек Юникода

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Функция выдает ошибку, если какое-либо из целых чисел не представляет допустимый символ XML. В Saxon набор допустимых символов XML зависит от того, выбрана ли версия XML 1.0 или 1.1 в [Конфигурация](https://www.saxonica.com/html/documentation12/javadoc/net/sf/saxon/Configuration.html).

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-codepoints-to-string)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/codepoints-to-string.html)
