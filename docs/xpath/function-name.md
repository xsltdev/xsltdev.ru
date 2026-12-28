---
description: Возвращает имя функции, идентифицируемой элементом функции.
---

# function-name()

Возвращает имя функции, идентифицируемой элементом функции.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 10, доступно во всех изданиях. Доступно для всех платформ._

## Синтаксис

```
function-name($func as function(*)) ➔  xs:QName?
```

Аргументы:

`$func`
: `function(*)`
: Функциональный элемент, имя которого является обязательным.

**Результат:** `xs:QName?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно в Saxon-HE с 10; в Saxon-PE/EE с 9.3.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-function-name)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/function-name.html)
