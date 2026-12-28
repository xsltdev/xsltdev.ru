---
description: Применяет элемент функции $f к последовательным парам элементов, взятым из $seq1 и одного из $seq2, возвращая конкатенацию результирующих последовательностей по порядку.
---

# for-each-pair()

Применяет элемент функции `$f` к последовательным парам элементов, взятым из `$seq1` и одного из `$seq2`, возвращая конкатенацию результирующих последовательностей по порядку.

_Доступно в XPath 3.0, XSLT 3.0, XQuery 3.0 и более поздних версиях. Из Saxon 10, доступно во всех редакциях. Реализовано в Saxon-PE и Saxon-EE, начиная с Saxon 9.6. Доступно для всех платформ._

## Синтаксис

```
for-each-pair($seq1 as item()*, $seq2 as item()*, $f as function(item(), item()) as item()*) ➔  item()*
```

Аргументы:

`$seq1`
: `item()*`
: Первая последовательность

`$seq2`
: `item()*`
: Вторая последовательность

`$f`
: `function(item(), item()) as item()*`
: Функция, которая будет применяться к каждой паре элементов из двух последовательностей.

**Результат:** `item()*`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Доступно в Saxon-HE с 10; в Saxon-PE/EE с 9.6.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-for-each-pair)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/for-each-pair.html)
