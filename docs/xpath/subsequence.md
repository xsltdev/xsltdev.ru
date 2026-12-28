---
description: Возвращает элементы в заданной последовательности от заданной начальной позиции до конца последовательности.
---

# subsequence()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
subsequence($sourceSeq as item()*, $startingLoc as xs:double) ➔  item()*
```

Возвращает элементы в заданной последовательности от заданной начальной позиции до конца последовательности.

Аргументы:

`$sourceSeq`
: `item()*`
: Входная последовательность

`$startingLoc`
: `xs:double`
: Позиция первого элемента входной последовательности, который будет включен в результат.

**Результат:** `item()*`

```
subsequence($sourceSeq as item()*, $startingLoc as xs:double, $length as xs:double) ➔  item()*
```

Возвращает элементы в заданной последовательности от заданной начальной позиции до конца последовательности или `$length` элементов, если их меньше.

Аргументы:

`$sourceSeq`
: `item()*`
: Входная последовательность

`$startingLoc`
: `xs:double`
: Позиция первого элемента входной последовательности, который будет включен в результат.

`$length`
: `xs:double`
: Количество элементов, которые будут включены в результат

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-subsequence)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/subsequence.html)
