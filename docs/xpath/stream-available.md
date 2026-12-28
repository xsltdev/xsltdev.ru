---
description: "Определяет, насколько это возможно, доступен ли документ для потоковой обработки с помощью xsl:source-document."
---

# stream-available()

Определяет, насколько это возможно, доступен ли документ для потоковой обработки с помощью [xsl:source-document](../xslt/xsl-source-document.md).

_Доступно в XSLT 3.0. Начиная с Saxon 9.8, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.6. Доступно для всех платформ._

## Синтаксис

```
stream-available($uri as xs:string?) ➔  xs:boolean
```

Аргументы:

`$uri`
: `xs:string?`
: URI документа

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.6.

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-stream-available)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/stream-available.html)
