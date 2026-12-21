---
title: Позиции для внесения в стоп-лист и сотрудник, установивший остаток (GetStopListAvailableProducts)
layout: default
tags: v10 v10preview4
---

Начиная с API V10Preview4 в `IOperationService` добавлен метод [`GetStopListAvailableProducts`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetStopListAvailableProducts.htm):

```cs
IReadOnlyList<IProduct> GetStopListAvailableProducts();
```

Метод возвращает позиции, которые можно внести в стоп-лист, — те же, что предлагает для выбора редактор стоп-листа iikoFront. Плагину не нужно повторять правила отбора редактора.

Перечень рассчитывается при каждом вызове по текущему меню. Позиции, которые уже стоят в стоп-листе, тоже возвращаются. Размеры позиций метод не возвращает, для них используйте `GetProductScaleSizes`. Метод не изменяет стоп-лист и не требует авторизации сотрудника.

### Сотрудник, установивший остаток

В [`ChangedStopListItem`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Common_ChangedStopListItem.htm) добавлено свойство [`OperationUser`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Common_ChangedStopListItem_OperationUser.htm) типа `IUser` — сотрудник, который последним установил остаток позиции. Это тот же сотрудник, которого редактор стоп-листа показывает в колонке «Внес». Свойство заполняется в текущих и в удалённых позициях результата [`GetChangedStopListItems`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetChangedStopListItems.htm).

* Продажа позиции уменьшает остаток, но не меняет `OperationUser` и `OperationDate`.
* У удалённой позиции возвращается сотрудник, установивший остаток, а не тот, кто вывел позицию из стоп-листа.
* Если сотрудник неизвестен, свойство равно `null`.

Во всех версиях API у удалённой позиции `OperationDate` теперь содержит дату последней установки остатка.

### См. также

* [Возможность редактировать стоп-лист]({{ site.baseurl }}{% post_url 2023-05-03-stop-list-edit %})
* [Формирование документа стоп-листа]({{ site.baseurl }}{% post_url 2026-11-17-stop-list-document %})
