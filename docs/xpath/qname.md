---
description: Создает значение QName из URI и локального имени. Вторым аргументом может быть лексическое QName, а префикс лексического QName возвращается в сконструированном значении для испо...
---

# QName()

Создает значение QName из URI и локального имени. Вторым аргументом может быть лексическое QName, а префикс лексического QName возвращается в сконструированном значении для использования, если оно преобразуется обратно в строку.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
QName($paramURI as xs:string?, $paramQName as xs:string) ➔  xs:QName
```

Аргументы:

`$paramURI`
: `xs:string?`
: Компонент URI пространства имен созданного QName

`$paramQName`
: `xs:string`
: Лексическое имя QName, которое предоставляет компонент локального имени созданного QName и, необязательно, префикс.

**Результат:** `xs:QName`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-QName)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/QName.html)
