---
description: Возвращает результат атомизации элемента контекста.
---

# data()

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
data() ➔  xs:anyAtomicType*
```

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях._

Возвращает результат атомизации элемента контекста.

Аргументы отсутствуют.

**Результат:** `xs:anyAtomicType*`

```
data($arg as item()*) ➔  xs:anyAtomicType*
```

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях._

Возвращает результат атомизации предоставленной последовательности.

Аргументы:

`$arg`
: `item()*`
: Значение, подлежащее атомизации

**Результат:** `xs:anyAtomicType*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Версия этой функции с нулевым аргументом доступна, начиная с Saxon 9.3, при условии, что включена поддержка XPath 3.0.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-data)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/data.html)
