---
description: Извлекает префиксный компонент значения QName. Возвращает пустую последовательность, если QName не имеет префикса.
---

# prefix-from-QName()

Извлекает префиксный компонент значения QName. Возвращает пустую последовательность, если QName не имеет префикса.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
prefix-from-QName($arg as xs:QName?) ➔  xs:NCName?
```

Аргументы:

`$arg`
: `xs:QName?`
: QName, компонент префикса которого требуется.

**Результат:** `xs:NCName?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-prefix-from-QName)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/prefix-from-QName.html)
