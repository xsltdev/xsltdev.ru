---
description: Сравнивает две последовательности на предмет глубокого равенства; строковые значения сравниваются с использованием указанного параметра сортировки; узлы сравниваются на предмет...
---

# deep-equal()

Сравнивает две последовательности на предмет глубокого равенства; строковые значения сравниваются с использованием указанного параметра сортировки; узлы сравниваются на предмет глубокого равенства имен и содержания.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
deep-equal($parameter1 as item()*, $parameter2 as item()*) ➔  xs:boolean
```

Аргументы:

`$parameter1`
: `item()*`
: Первое значение для сравнения

`$parameter2`
: `item()*`
: Второе значение для сравнения

**Результат:** `xs:boolean`

```
deep-equal($parameter1 as item()*, $parameter2 as item()*, $collation as xs:string) ➔  xs:boolean
```

Аргументы:

`$parameter1`
: `item()*`
: Первое значение для сравнения

`$parameter2`
: `item()*`
: Второе значение для сравнения

`$collation`
: `xs:string`
: Параметры сортировки, которые будут использоваться при каждом сравнении строк.

**Результат:** `xs:boolean`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Реализация Saxon обрабатывает карты, как описано для спецификации `deep-equal` в [Рекомендации XSLT 3.0](http://www.w3.org/TR/xslt-30/#func-deep-equal).

Также доступен специфичный для Saxon вариант этой функции с дополнительными опциями сравнения: см. `saxon:deep-equal`.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-deep-equal)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/deep-equal.html)

## См. также

-   [saxon:deep-equal()](https://www.saxonica.com/html/documentation12/functions/saxon/deep-equal.html)
