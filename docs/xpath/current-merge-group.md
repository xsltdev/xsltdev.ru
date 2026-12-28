---
description: "Возвращает содержимое текущей группы элементов, обрабатываемых xsl:merge-action."
---

# current-merge-group()

Возвращает содержимое текущей группы элементов, обрабатываемых [xsl:merge-action](../xslt/xsl-merge-action.md).

_Доступно в XSLT 3.0. Начиная с Saxon 9.8, доступно во всех редакциях. Доступно для всех платформ._

## Синтаксис

```
current-merge-group() ➔  item()*
```

Аргументы отсутствуют.

**Результат:** `item()*`

```
current-merge-group($source as xs:string) ➔  item()*
```

Аргументы:

`$source`
: `xs:string`
: Имя источника слияния

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Функция `current-merge-group()` представлена ​​в Saxon 9.6, отражая изменения в спецификации XSLT 3.0. Он заменяет `current-group()`, который был перегружен для обработки слияния в более ранних версиях. В Saxon 9.6 реализация этой функции не соответствовала последней версии спецификации W3C. Вместо возврата карты он возвращал последовательность, содержащую все элементы текущей группы, независимо от того, из какого источника слияния они поступили. Начиная с Saxon 9.7, реализация соответствует окончательной Рекомендации.

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-current-merge-group)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/current-merge-group.html)

## См. также

-   [fn:current-merge-key()](current-merge-key.md)
