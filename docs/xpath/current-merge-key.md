---
description: "Используемый в xsl:merge-action, он возвращает значение, которое является ключом слияния элементов, обрабатываемых этой активацией xsl:merge-action."
---

# current-merge-key()

Используемый в [xsl:merge-action](../xslt/xsl-merge-action.md), он возвращает значение, которое является ключом слияния элементов, обрабатываемых этой активацией `xsl:merge-action`.

_Доступно в XSLT 3.0. Начиная с Saxon 9.8, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
current-merge-key() ➔  xs:anyAtomicType*
```

Аргументы отсутствуют.

**Результат:** `xs:anyAtomicType*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Представлено в Saxon 9.6; ранее для этой цели был перегружен `current-grouping-key()`.

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-current-merge-key)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/current-merge-key.html)

## См. также

-   [fn:current-merge-group()](current-merge-group.md)
