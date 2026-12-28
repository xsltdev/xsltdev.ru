---
description: Возвращает значение, которое можно использовать для сопоставления строк по заданным параметрам сортировки. Если две строки равны при заданном сопоставлении, то collation-key() п...
---

# collation-key()

Возвращает значение, которое можно использовать для сопоставления строк по заданным параметрам сортировки. Если две строки равны при заданном сопоставлении, то `collation-key()` при применении к этим двум строкам возвращает значения, которые сравниваются равными.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Начиная с Saxon 9.7, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
collation-key($key as xs:string) ➔  xs:base64Binary
```

Аргументы:

`$key`
: `xs:string`
: Строка, для которой требуется ключ сопоставления.

**Результат:** `xs:base64Binary`

```
collation-key($key as xs:string, $collation as xs:string) ➔  xs:base64Binary
```

Аргументы:

`$key`
: `xs:string`
: Строка, для которой требуется ключ сопоставления.

`$collation`
: `xs:string`
: URI сопоставления

**Результат:** `xs:base64Binary`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Полностью доступен начиная с Saxon 9.7. Доступно начиная с Saxon 9.6 для использования с включенным XSLT 3.0.

Начиная с версии 9.7.0.10 реализация всегда возвращает ключ сопоставления как значение типа `xs:base64Binary`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-collation-key)
-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-collation-key)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/collation-key.html)
