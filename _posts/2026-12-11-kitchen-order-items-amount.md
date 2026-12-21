---
title: Регистрация количества приготовленных блюд кухонного заказа (ChangeKitchenOrderItemsAmount)
layout: default
tags: v10 v10preview4
---

Начиная с API V10Preview4 в `IOperationService` добавлен метод [`ChangeKitchenOrderItemsAmount`](https://iiko.github.io/front.api.sdk/v10/html/Overload_Resto_Front_Api_IOperationService_ChangeKitchenOrderItemsAmount.htm). Он подтверждает или корректирует количество приготовленного блюда — так же, как это делает повар на экране кухни iikoFront при переводе весового блюда в статус «Приготовлено».

```cs
KitchenOrderItemsAmountChangeResult ChangeKitchenOrderItemsAmount(IKitchenOrder order, IDictionary<IKitchenOrderProductItem, decimal> newAmounts);
KitchenOrderItemsAmountChangeResult ChangeKitchenOrderItemsAmount(IKitchenOrder order, IDictionary<IKitchenOrderProductItem, decimal> newAmounts, ICredentials credentials);
KitchenOrderItemsAmountChangeResult ChangeKitchenOrderItemsAmount(Guid kitchenOrderId, IDictionary<IKitchenOrderProductItem, decimal> newAmounts);
KitchenOrderItemsAmountChangeResult ChangeKitchenOrderItemsAmount(Guid kitchenOrderId, IDictionary<IKitchenOrderProductItem, decimal> newAmounts, ICredentials credentials);
```

Количество передаётся абсолютным значением в единице измерения блюда и должно быть больше нуля. Если оно равно текущему, позиция только подтверждается. Статус приготовления метод не меняет.

Изменить можно только неудалённые позиции, у которых [`CanChangeCookedDishAmount`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Kitchen_IKitchenOrderProductItem_CanChangeCookedDishAmount.htm) равно `true`, и только до печати счёта. Иначе выбрасывается `ConstraintViolationException`. Перегрузки с `ICredentials` выполняются от имени сотрудника и требуют права `CAN_CREATE_KITCHEN_ORDERS`, как и [изменение статусов от имени пользователя]({{ site.baseurl }}{% post_url 2026-06-26-kitchen-status-with-credentials %}). Перегрузки без `ICredentials` право не проверяют.

### Результат

[`KitchenOrderItemsAmountChangeResult`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Kitchen_KitchenOrderItemsAmountChangeResult.htm) содержит идентификаторы позиций:

* `RegisteredItemIds` — позиции, принятые главной кассой: и изменённые, и подтверждённые без изменения;
* `ChangedItemIds` — позиции, количество которых действительно изменилось.

Если главная касса недоступна, выбрасывается `ServerConnectionException`. Обновлённый кухонный заказ плагин получает через [`KitchenOrderChanged`]({{ site.baseurl }}{% post_url 2025-09-16-get-kitchen-order-changed %}).

### Новые свойства

В [`IKitchenOrderProductItem`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Kitchen_IKitchenOrderProductItem.htm):

* `CanChangeCookedDishAmount` — настройки блюда разрешают корректировать количество на кухне;
* `CookedDishAmountChanged` — количество подтверждено, в том числе без изменения. Признак сбрасывается, когда приготовленное блюдо возвращают в готовку.

Для расчёта весовых нормативов по [технологической карте]({{ site.baseurl }}{% post_url 2026-06-08-assembly-charts %}):

* `IProduct.UnitWeight` — вес одной единицы измерения продукта в килограммах;
* `IProduct.IsCalculatedUnitWeight` — вес единицы рассчитывается по техкарте, `UnitWeight` не используется;
* `IMeasuringUnit.Type` — тип единицы измерения ([`MeasuringUnitType`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Assortment_MeasuringUnitType.htm)): `Kilogram`, `Litre`, `Portion`, `Piece`, `Custom`.
