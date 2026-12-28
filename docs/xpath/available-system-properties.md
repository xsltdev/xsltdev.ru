---
description: Возвращает список имен системных свойств, которые подходят для передачи в system-property(), в виде последовательности QNames.
---

# available-system-properties()

Возвращает список имен системных свойств, которые подходят для передачи в `system-property()`, в виде последовательности QNames.

_Доступно в XSLT 3.0. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
available-system-properties() ➔  xs:QName*
```

Аргументы отсутствуют.

**Результат:** `xs:QName*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7.

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-available-system-properties)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/available-system-properties.html)

## См. также

-   [fn:system-property()](system-property.md)
