---
description: Возвращает набор различных значений, присутствующих в данной последовательности.
---

# distinct-values()

Возвращает набор различных значений, присутствующих в данной последовательности.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
distinct-values($arg as xs:anyAtomicType*) ➔  xs:anyAtomicType*
```

Аргументы:

`$arg`
: `xs:anyAtomicType*`
: Последовательность, подлежащая дедупликации

**Результат:** `xs:anyAtomicType*`

```
distinct-values($arg as xs:anyAtomicType*, $collation as xs:string) ➔  xs:anyAtomicType*
```

Аргументы:

`$arg`
: `xs:anyAtomicType*`
: Последовательность, подлежащая дедупликации

`$collation`
: `xs:string`
: Параметры сортировки, используемые для сравнения строк

**Результат:** `xs:anyAtomicType*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Текущая реализация Saxon возвращает значения в «порядке первого появления», но нельзя предполагать, что так будет всегда.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-distinct-values)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/distinct-values.html)
