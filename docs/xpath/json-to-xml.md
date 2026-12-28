---
description: Анализирует строку, предоставленную в виде текста JSON, и возвращает результаты в виде узла документа XML.
---

# json-to-xml()

Анализирует строку, предоставленную в виде текста JSON, и возвращает результаты в виде узла документа XML.

_Доступно в XPath 3.1, XSLT 3.0 и XQuery 3.1. Доступно во всех изданиях Saxon. Реализовано начиная с Saxon 9.7. Доступно для всех платформ._

## Синтаксис

```
json-to-xml($json-text as xs:string?) ➔  document-node()?
```

Аргументы:

`$json-text`
: `xs:string?`
: Входной текст JSON

**Результат:** `document-node()?`

```
json-to-xml($json-text as xs:string?, $options as map(*)) ➔  document-node()?
```

Аргументы:

`$json-text`
: `xs:string?`
: Входной текст JSON

`$options`
: `map(*)`
: Используется для управления способом синтаксического анализа.

**Результат:** `document-node()?`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно начиная с Saxon 9.7. Распознаваемые параметры синтаксического анализа: `'liberal':true()|false()`, `'duplicates':'reject'|'use-first'|'retain'`, `'validate':true()|false()`, `'escape':true()|false()`, `'fallback':(function)`. Полную информацию смотрите в спецификации. Использование опции `fallback` доступно в Saxon-HE начиная с Saxon 10; но в более ранних версиях требуется Saxon-PE или Saxon-EE.

Эффект от опции `liberal=true()` см. в [parse-json()](parse-json.md).

Реализация Saxon также предлагает дополнительную опцию: `'number-parser' : xs:decimal#1` приводит к тому, что числовые значения в исходном JSON доставляются как значения `xs:decimal`, а не `xs:double`. Это полезно, когда значения требуют более высокой точности, чем сохраняется `xs:double`. Также возможно вернуть строковое значение в том виде, в котором оно записано, используя опцию `'number-parser' : xs:string#1`. В общем случае значением опции является любая функция, которая принимает на вход строковое значение в том виде, в котором оно записано, и которая возвращает атомарное значение, содержащее желаемое представление числа.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-json-to-xml)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/json-to-xml.html)

## См. также

-   [fn:parse-json()](parse-json.md)
-   [fn:json-doc()](json-doc.md)
-   [fn:xml-to-json()](xml-to-json.md)
