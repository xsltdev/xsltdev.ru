---
description: "Возвращает содержимое текущей группы, выбранной с помощью xsl:for-each-group."
---

# current-group()

Возвращает содержимое текущей группы, выбранной с помощью [xsl:for-each-group](../xslt/xsl-for-each-group.md).

_Доступно в XSLT 2.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
current-group() ➔  item()*
```

Аргументы отсутствуют.

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon 9.3 и более ранние версии реализуют определение этой функции в XSLT 2.0. Дополнительное поведение, связанное с инструкцией [xsl:merge](../xslt/xsl-merge.md), было реализовано в Saxon 9.4 и 9.5, но исключено в версии 9.6, поскольку была изменена спецификация W3C XSLT 3.0; это использование `current-group()` было заменено на [current-merge-group()](current-merge-group.md).

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-current-group)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/current-group.html)
