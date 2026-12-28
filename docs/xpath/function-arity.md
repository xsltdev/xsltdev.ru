---
description: Возвращает арность функции, идентифицируемой элементом функции.
---

# function-arity()

Возвращает арность функции, идентифицируемой элементом функции.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.6. Доступно для всех платформ._

## Синтаксис

```
function-arity($func as function(*)) ➔  xs:integer
```

Аргументы:

`$func`
: `function(*)`
: Функциональный элемент, арность которого требуется

**Результат:** `xs:integer`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно в Saxon-HE с 10; в Saxon-PE/EE с 9.6.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-function-arity)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/function-arity.html)
