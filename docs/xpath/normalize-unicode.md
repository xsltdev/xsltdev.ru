---
description: Преобразует строку в форму нормализации Юникода NFC, изменяя способ представления объединяемых символов.
---

# normalize-unicode()

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
normalize-unicode($arg as xs:string?) ➔  xs:string
```

Преобразует строку в форму нормализации Юникода NFC, изменяя способ представления объединяемых символов.

Аргументы:

`$arg`
: `xs:string?`
: Строка, которую нужно нормализовать

**Результат:** `xs:string`

```
normalize-unicode($arg as xs:string?, $normalizationForm as xs:string) ➔  xs:string
```

Преобразует строку в указанную форму нормализации Юникода, изменяя способ представления объединяемых символов.

Аргументы:

`$arg`
: `xs:string?`
: Строка, которую нужно нормализовать

`$normalizationForm`
: `xs:string`
: Применяемая форма нормализации Юникода

**Результат:** `xs:string`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon поддерживает формы нормализации NFC, NFD, NFKC и NFKD.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-normalize-unicode)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/normalize-unicode.html)
