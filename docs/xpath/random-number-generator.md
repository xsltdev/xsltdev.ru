---
description: Возвращает генератор случайных чисел, который можно использовать для генерации последовательностей случайных чисел.
---

# random-number-generator()

Возвращает генератор случайных чисел, который можно использовать для генерации последовательностей случайных чисел.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
random-number-generator() ➔  map(xs:string, item())
```

Аргументы отсутствуют.

**Результат:** `map(xs:string, item())`

```
random-number-generator($seed as xs:anyAtomicType?) ➔  map(xs:string, item())
```

Аргументы:

`$seed`
: `xs:anyAtomicType?`
: Поставляемые семена

**Результат:** `map(xs:string, item())`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно в Saxon-HE с 10; в Saxon-PE/EE с 9.7.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-random-number-generator)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/random-number-generator.html)
