---
description: Возвращает наименьшее значение в последовательности сопоставимых элементов.
---

# min()

Возвращает наименьшее значение в последовательности сопоставимых элементов.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
min($arg as xs:anyAtomicType*) ➔  xs:anyAtomicType?
```

Аргументы:

`$arg`
: `xs:anyAtomicType*`
: Входная последовательность

**Результат:** `xs:anyAtomicType?`

```
min($arg as xs:anyAtomicType*, $collation as xs:string) ➔  xs:anyAtomicType?
```

Аргументы:

`$arg`
: `xs:anyAtomicType*`
: Входная последовательность

`$collation`
: `xs:string`
: Параметры сортировки, которые будут использоваться при сравнении строк

**Результат:** `xs:anyAtomicType?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon также (для совместимости) реализует функцию [math:min()](https://www.saxonica.com/html/documentation12/functions/exslt-math/min.html) в пространстве имен `http://exslt.org/math`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-min)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/min.html)
