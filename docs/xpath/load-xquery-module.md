---
description: Предоставляет доступ к общедоступным функциям и глобальным переменным динамически загружаемого библиотечного модуля XQuery.
---

# load-xquery-module()

Предоставляет доступ к общедоступным функциям и глобальным переменным динамически загружаемого библиотечного модуля XQuery.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Требуется Saxon-EE. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
load-xquery-module($module-uri as xs:string) ➔  map(*)
```

Аргументы:

`$module-uri`
: `xs:string`
: Пространство имен модуля целевой библиотеки

**Результат:** `map(*)`

```
load-xquery-module($module-uri as xs:string, $options as map(*)) ➔  map(*)
```

Аргументы:

`$module-uri`
: `xs:string`
: Пространство имен модуля целевой библиотеки

`$options`
: `map(*)`
: Используется для управления способом работы функции.

**Результат:** `map(*)`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7. Доступные опции указаны в спецификации. Специальных параметров конфигурации Saxon для использования с параметром `vendor-options` не существует.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-load-xquery-module)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/load-xquery-module.html)
