---
description: Возвращает значение системной переменной среды, если она существует.
---

# environment-variable()

Возвращает значение системной переменной среды, если она существует.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Начиная с Saxon 9.6, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
environment-variable($name as xs:string) ➔  xs:string?
```

Аргументы:

`$name`
: `xs:string`
: Имя необходимой переменной среды

**Результат:** `xs:string?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализован в Saxon 9.3 под названием `get-environment-variable`; имя изменено на `environment-variable` в саксонской версии 9.4. Доступно при условии, что XPath 3.0 включен.

Реализовано на саксонском языке с использованием метода Java `System.getenv()`. Правило спецификации XPath, требующее, чтобы результат был детерминированным, не применяется.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-environment-variable)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/environment-variable.html)
