---
description: Выдает ошибку.
---

# error()

Выдает ошибку.

_Доступно в XPath 2.0, XSLT 2.0, XQuery 1.0 и более поздних версиях. Доступно во всех изданиях Saxon. Доступно для всех платформ._

## Синтаксис

```
error() ➔  none
```

Аргументы отсутствуют.

**Результат:** `none`

```
error($code as xs:QName) ➔  none
```

Аргументы:

`$code`
: `xs:QName`
: Код ошибки, который будет возвращен

**Результат:** `none`

```
error($code as xs:QName?, $description as xs:string) ➔  none
```

Аргументы:

`$code`
: `xs:QName?`
: Код ошибки, который будет возвращен

`$description`
: `xs:string`
: Сообщение об ошибке

**Результат:** `none`

```
error($code as xs:QName?, $description as xs:string, $error-object as item()*) ➔  none
```

Аргументы:

`$code`
: `xs:QName?`
: Код ошибки, который будет возвращен

`$description`
: `xs:string`
: Сообщение об ошибке

`$error-object`
: `item()*`
: Объект или значение, связанное с ошибкой

**Результат:** `none`

## Пространство имен

`http://www.w3.org/2005/xpath-functions`

## Заметки по реализации Saxon

Saxon допускает, чтобы первым аргументом была пустая последовательность, рассматривая это как эквивалент вызова `fn:error()` без аргументов. Код ошибки (локальная часть и часть URI пространства имен) записывается как часть исключения, которое передается в определенный пользователем JAXP `ErrorListener` или возвращается вызывающему приложению. Значение `$description` можно получить, вызвав `getMessage()` на объекте `Exception`. Подробности об ошибке также доступны для части `catch` вызова при использовании конструкции try/catch XQuery 3.0 или XSLT 3.0.

## Ссылки

-   [XPath 3.1 Functions and Operators](https://www.w3.org/TR/xpath-functions-31/#func-error)
-   [Saxon](https://www.saxonica.com/html/documentation12/functions/fn/error.html)
