---
description: Возвращает все элементы последовательности, кроме первого.
---

# tail()

Возвращает все элементы последовательности, кроме первого.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
tail($arg as item()*) ➔  item()*
```

Аргументы:

`$arg`
: `item()*`
: Последовательность, хвост которой требуется

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.3 при условии, что XPath 3.0 включен.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-tail)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/tail.html)
