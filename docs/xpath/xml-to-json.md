---
description: Преобразует дерево XML, формат которого соответствует XML-представлению JSON, определенному в спецификации, в строку, соответствующую грамматике JSON.
---

# xml-to-json()

Преобразует дерево XML, формат которого соответствует XML-представлению JSON, определенному в спецификации, в строку, соответствующую грамматике JSON.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
xml-to-json($input as node()?) ➔  xs:string?
```

Аргументы:

`$input`
: `node()?`
: Входное XML-дерево

**Результат:** `xs:string?`

```
xml-to-json($input as node()?, $options as map(*)) ➔  document-node()?
```

Аргументы:

`$input`
: `node()?`
: Входное XML-дерево

`$options`
: `map(*)`
: Используется для управления способом преобразования.

**Результат:** `document-node()?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7. Единственный признанный вариант — `'indent':true()|false()`. Полную информацию смотрите в спецификации.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-xml-to-json)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/xml-to-json.html)

## См. также

-   [fn:json-to-xml()](json-to-xml.md)
