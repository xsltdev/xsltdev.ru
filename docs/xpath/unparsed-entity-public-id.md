---
description: Возвращает общедоступный идентификатор неанализируемой сущности по ее имени.
---

# unparsed-entity-public-id()

Возвращает общедоступный идентификатор неанализируемой сущности по ее имени.

_Доступно в XSLT 2.0 и более поздних версиях. Доступно в XSLT 3.0. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
unparsed-entity-public-id($entity-name as xs:string) ➔  xs:string
```

_Доступно в XSLT 2.0 и более поздних версиях._

Аргументы:

`$entity-name`
: `xs:string`
: Имя неанализируемой сущности

**Результат:** `xs:string`

```
unparsed-entity-public-id($entity-name as xs:string, $doc as node()) ➔  xs:string
```

_Доступно в XSLT 3.0._

Аргументы:

`$entity-name`
: `xs:string`
: Имя неанализируемой сущности

`$doc`
: `node()`
: Узел в содержащем документе

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-unparsed-entity-public-id)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/unparsed-entity-public-id.html)

## См. также

-   [fn:unparsed-entity-uri()](unparsed-entity-uri.md)
-   [saxon:unparsed-entities()](https://www.saxonica.com/html/documentation12/functions/saxon/unparsed-entities.html)
