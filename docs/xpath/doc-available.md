---
description: Возвращает true, если документ с данным URI может быть успешно загружен, в противном случае — false.
---

# doc-available()

Возвращает true, если документ с данным URI может быть успешно загружен, в противном случае — false.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
doc-available($uri as xs:string?) ➔  xs:boolean
```

Аргументы:

`$uri`
: `xs:string?`
: URI требуемого документа (относительно статического базового URI).

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon эффективно выполняет функцию `doc()` и возвращает true, если она завершилась успешно; в качестве побочного эффекта документ будет доступен в памяти для использования при последующем вызове функции `doc()` с этим URI.

Предоставленный пользователем `URIResolver` вызывается так же, как и функция `doc()`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-doc-available)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/doc-available.html)
