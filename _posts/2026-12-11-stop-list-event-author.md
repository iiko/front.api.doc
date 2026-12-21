---
title: Автор событий стоп-листа при изменении через API
layout: default
tags: v8 v9 v10 v10preview1 v10preview2 v10preview3 v10preview4
---

Начиная с iikoFront 9.8.2 при изменении стоп-листа через API автором событий в журнале событий становится сотрудник, чьи [`ICredentials`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Security_ICredentials.htm) переданы в вызов. Изменение действует во всех поддерживаемых версиях API, сигнатуры методов не менялись.

Раньше автором события о добавлении позиции в стоп-лист или удалении из него записывался сотрудник, вошедший в интерфейс iikoFront, а если никто не вошёл — событие оставалось без автора. Переданные `ICredentials` использовались только для проверки прав. Теперь по журналу видно, кто именно изменил стоп-лист через плагин, например какой повар поставил блюдо в стоп на кухонном экране.

Изменение затрагивает методы:

* `AddProductToStopList`, `AddProductsToStopList`;
* `SetStopListProductRemainingAmount`, `SetStopListProductsRemainingAmounts`;
* `RemoveProductFromStopList`, `RemoveProductsFromStopList`;
* `ClearStopList`.

Если плагин передаёт результат `GetDefaultCredentials`, автором события будет системный пользователь плагина. При изменении стоп-листа в интерфейсе iikoFront автором по-прежнему записывается вошедший сотрудник.

### См. также

* [Возможность редактировать стоп-лист]({{ site.baseurl }}{% post_url 2023-05-03-stop-list-edit %})
* [Пакетный стоп-лист]({{ site.baseurl }}{% post_url 2024-02-02-batch-stoplist %})
