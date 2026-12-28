---
description: Возвращает последовательность узлов элементов, значение ID которых соответствует значению одного или нескольких значений IDREF, указанных в $arg.
---

# element-with-id()

Возвращает последовательность узлов элементов, значение `ID` которых соответствует значению одного или нескольких значений `IDREF`, указанных в `$arg`.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
element-with-id($arg as xs:string*) ➔  element()*
```

Аргументы:

`$arg`
: `xs:string*`
: Искомое значение идентификатора в документе, содержащем узел контекста.

**Результат:** `element()*`

```
element-with-id($arg as xs:string*, $node as node()) ➔  element()*
```

Аргументы:

`$arg`
: `xs:string*`
: Искомое значение идентификатора

`$node`
: `node()`
: Узел (обычно корень) искомого документа.

**Результат:** `element()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-element-with-id)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/element-with-id.html)
