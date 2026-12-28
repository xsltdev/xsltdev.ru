---
description: Возвращает список имен переменных среды, которые подходят для передачи в environment-variable(), в виде (возможно, пустой) последовательности строк.
---

# available-environment-variables()

Возвращает список имен переменных среды, которые подходят для передачи в `environment-variable()`, в виде (возможно, пустой) последовательности строк.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
available-environment-variables() ➔  xs:string*
```

Аргументы отсутствуют.

**Результат:** `xs:string*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализовано начиная с Saxon 9.4, но без соблюдения правила, согласно которому результат должен быть детерминированным.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-available-environment-variables)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/available-environment-variables.html)

## См. также

-   [fn:environment-variable()](environment-variable.md)
