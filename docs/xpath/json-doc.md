---
description: Считывает внешний ресурс, содержащий JSON, и возвращает результат анализа ресурса как JSON.
---

# json-doc()

Считывает внешний ресурс, содержащий JSON, и возвращает результат анализа ресурса как JSON.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
json-doc($href as xs:string?) ➔  item()?
```

Аргументы:

`$href`
: `xs:string?`
: URI файла JSON, который нужно прочитать.

**Результат:** `item()?`

```
json-doc($href as xs:string?, $options as map(*)) ➔  item()?
```

Аргументы:

`$href`
: `xs:string?`
: URI файла JSON, который нужно прочитать.

`$options`
: `map(*)`
: Опции парсинга

**Результат:** `item()?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7. Распознаваемые параметры синтаксического анализа: `'liberal':true()|false()`, `'duplicates':'reject'|'use-first'|'retain'`, `'escape':true()|false()`, `'fallback':(function)`. Полную информацию смотрите в спецификации. Использование опции `fallback` доступно в Saxon-HE начиная с Saxon 10; но в более ранних версиях требуется Saxon-PE или Saxon-EE.

Эффект от опции `liberal=true()` см. в [parse-json()](parse-json.md).

Реализация Saxon также предлагает дополнительную опцию: `'number-parser' : xs:decimal#1` приводит к тому, что числовые значения в исходном JSON доставляются как значения `xs:decimal`, а не `xs:double`. Это полезно, когда значения требуют более высокой точности, чем сохраняется `xs:double`. Также возможно вернуть строковое значение в том виде, в котором оно записано, используя опцию `'number-parser' : xs:string#1`. В общем случае значением опции является любая функция, которая принимает на вход строковое значение в том виде, в котором оно записано, и которая возвращает атомарное значение, содержащее желаемое представление числа.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-json-doc)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/json-doc.html)

## См. также

-   [fn:parse-json()](parse-json.md)
-   [fn:json-to-xml()](json-to-xml.md)
