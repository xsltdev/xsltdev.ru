---
description: Возвращает true, если тип с данным именем доступен, в противном случае — false.
---

# type-available()

Возвращает true, если тип с данным именем доступен, в противном случае — false.

_Доступно в XSLT 2.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
type-available($type as xs:string) ➔  xs:boolean
```

Аргументы:

`$type`
: `xs:string`
: Имя требуемого типа в виде лексического QName

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализация Saxon имеет небольшое ограничение: если аргумент известен только во время выполнения, функция проверяет, существует ли тип в конфигурации времени выполнения, что не обязательно доказывает, что он присутствовал в статическом контексте.

В Saxon функцию `type-available()` можно использовать для проверки доступности классов Java. Например, `type-available('jt:java.util.HashMap')` возвращает true, где префикс `jt` привязан к URI `http://saxon.sf.net/java-type`.

## Ссылки

-   [XSLT 3.0 Specification](https://www.w3.org/TR/xslt-30/#func-type-available)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/type-available.html)
