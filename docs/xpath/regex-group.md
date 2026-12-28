---
description: "Возвращает содержимое подстроки, соответствующей n-му подвыражению в регулярном выражении, обработанном с использованием xsl:analyze-string."
---

# regex-group()

Возвращает содержимое подстроки, соответствующей n-му подвыражению в регулярном выражении, обработанном с использованием [xsl:analyze-string](../xslt/xsl-analyze-string.md).

_Доступно в XSLT 2.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
regex-group($group-number as xs:integer) ➔  xs:string
```

Аргументы:

`$group-number`
: `xs:integer`
: Целое число, идентифицирующее группу

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-regex-group)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/regex-group.html)
