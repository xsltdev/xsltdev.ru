---
description: "Возвращает значение после спуска выбранного аккумулятора в узле контекста. См. xsl:accumulator для получения дополнительной информации об аккумуляторах."
---

# accumulator-after()

Возвращает значение после спуска выбранного аккумулятора в узле контекста. См. [xsl:accumulator](../xslt/xsl-accumulator.md) для получения дополнительной информации об аккумуляторах.

_Доступно в XSLT 3.0. Начиная с Saxon 9.8, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.6. Доступно для всех платформ._

## Синтаксис

```
accumulator-after($name as xs:string) ➔  item()*
```

Аргументы:

`$name`
: `xs:string`
: Название аккумулятора

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-accumulator-after)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/accumulator-after.html)

## См. также

-   [fn:accumulator-before()](accumulator-before.md)
