---
title: Как работать с результатом обработчиков событий перед операциями с заказом
layout: default
tags: v10 v10preview4
permalink: /v10/ru/OrderOperationVerdict.html
---

Начиная с API V10Preview4 плагин может не только отменить операцию с заказом, но и объяснить причину отказа плагину, который эту операцию начал.

## Как это работает

1. Плагин (плагин-инициатор) вызывает метод `IOperationService`, например `PrintBillCheque`.
2. Перед операцией печати пречека фронт публикует событие, например `BeforeOrderBill`. Обработчик события (плагин-валидатор) вместе с данными о заказе получает данные плагина-инициатора.
3. Плагин-валидатор в методе-обработчике события решает, можно ли выполнить операцию, и возвращает [`OrderOperationVerdict`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderOperationVerdict.htm): разрешить или запретить.
4. Если хотя бы один обработчик запретил операцию, она не выполняется, и метод из шага 1 бросает [`OrderOperationRejectedException`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Exceptions_OrderOperationRejectedException.htm) с причинами отказа от всех запретивших плагинов.

## События

В [`INotificationService`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_INotificationService.htm) добавлены 3 новых события:

| Событие | Операция |
|---|---|
| [`BeforeOrderSplittedByCashRegisters`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderSplittedByCashRegisters.htm) | разделение заказа по ФР и системам налогообложения |
| [`BeforeOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderStorned.htm) | сторнирование закрытого заказа |
| [`BeforePastOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforePastOrderStorned.htm) | возврат товаров |

А также изменены 5 существующих событий: к их аргументам добавлены данные плагина-инициатора, и обработчик теперь возвращает `OrderOperationVerdict`.

| Событие | Операция |
|---|---|
| [`BeforeOrderBill`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderBill.htm), [`BeforeOrderBillWithOrderId`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderBillWithOrderId.htm) | пречек |
| [`BeforeProceedOrderPayment`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeProceedOrderPayment.htm) | оплата |
| [`BeforeOrderClose`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderClose.htm) | закрытие заказа после оплаты |
| [`BeforeDeleteOrder`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeDeleteOrder.htm) | удаление заказа |

## Аргументы событий

В аргументах этих 8 событий, кроме данных операции, также передаются данные плагина, который начал операцию через API:

- `initiatorPluginName` — имя плагина;
- `initiatorPluginVersion` — версия плагина, может быть `null`;
- `initiatorPluginModuleId` — идентификатор модуля плагина.

Все три значения `null`, если операция инициирована через UI фронта. Если оплату или разделение по ФР запросил ведомый терминал, на главной кассе эти параметры также `null`.

В аргументы обработчика нового события `BeforeOrderSplittedByCashRegisters` также передаются данные о будущих заказах, которые должны образоваться после разделения — `parts` ([`OrderSplitPart`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderSplitPart.htm)).

В обработчик `BeforePastOrderStorned` уходят данные возврата `stornoInfo` нового типа [`PastOrderStornoInfo`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_PastOrderStornoInfo.htm).

## Что возвращает обработчик

Обработчик любого из этих 8 событий возвращает [`OrderOperationVerdict`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderOperationVerdict.htm):

- `OrderOperationVerdict.Allowed()` или `null` — операция разрешена.
- `OrderOperationVerdict.Rejected(error, businessData)` — операция запрещена:
  - `error` — [`OrderOperationVerdictError`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderOperationVerdictError.htm) с кодом и сообщением. Код задаёт плагин-валидатор. Значения около `int.MaxValue` зарезервированы фронтом. При `error == null` метод бросает `ArgumentNullException`.
  - `businessData` — необязательные данные для плагина-инициатора, не длиннее 100 000 символов. При более длинной строке метод бросает `ArgumentOutOfRangeException`.

Обработчик может также бросить `OperationCanceledException` — это тоже запрещает операцию, даже если сообщение пустое. В плагин уйдёт отказ с кодом `OrderOperationVerdictError.CancelledErrorCode` (`int.MaxValue - 1`) и сообщением исключения. Важно: раньше исключения с пустым сообщением отбрасывались, и операция продолжалась. Теперь исключения с пустым сообщением запрещают операцию и у плагинов на версиях API до V10Preview4.

## Что получает плагин-инициатор

При отказе метод `IOperationService`, которым плагин начал операцию, бросает [`OrderOperationRejectedException`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Exceptions_OrderOperationRejectedException.htm):

- `Rejections` — отказы всех запретивших плагинов, [`OrderOperationVerdictRejection`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderOperationVerdictRejection.htm): код и сообщение (`Error`), имя и версия плагина, `BusinessData`;
- `Message` — сообщение первого отказа.

## Когда вызываются новые события

- `BeforeOrderSplittedByCashRegisters` — перед разделением заказа по ФР и системам налогообложения, до создания новых заказов.
- `BeforeOrderStorned` — перед сторнированием закрытого заказа, кем бы оно ни было инициировано: плагином через [`StornoOrder`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_StornoOrder.htm), кассиром или самим фронтом в рамках другой операции.
- `BeforePastOrderStorned` — перед возвратом товаров.

Обработчики `BeforeOrderStorned` и `BeforePastOrderStorned` вызываются до возврата денег и печати чека возврата.

## Особые случаи

- Плагин-инициатор на версиях API до V10Preview4 при отказе получает исключения тех же типов, что и до V10Preview4 — без кода и `businessData`. Текст отказа формируется из сообщений отказов. Если сообщений нет — `… operation is rejected by plugins: <имена плагинов>.`
- Если терминал ведомый, а `isPaymentLocal` / `doLocal` равен `false`, отказ в пречеке или закрытии приходит как `PaymentActionFailedException`.
- При разделении по ФР, запрошенном ведомым терминалом, если плагин-валидатор возвращает отказ, ведомый терминал получает общую ошибку оплаты без кода и данных отказа: кассиру показывается общее сообщение о невозможности провести операцию. Если разделение запрещено при оплате на этом же терминале, кассир видит текст отказа.
- `BeforeProceedOrderPaymentOperationException` из V10Preview4 удалён.

## Примеры

Плагин-валидатор запрещает пречек, плагин-инициатор узнаёт причину:

```csharp
// Плагин-валидатор
var subscription = PluginContext.Notifications.BeforeOrderBill.Subscribe(x =>
{
    if (!IsBillAllowed(x.order))
        // 1001 — код этого плагина-валидатора, iikoFront его не трактует
        return OrderOperationVerdict.Rejected(
            new OrderOperationVerdictError(1001, "Пречек запрещён"),
            businessData: x.order.Id.ToString());
    return OrderOperationVerdict.Allowed();
});

// Плагин-инициатор
try
{
    PluginContext.Operations.PrintBillCheque(order, credentials);
}
catch (OrderOperationRejectedException ex)
{
    foreach (var r in ex.Rejections)
        PluginContext.Log.Warn($"{r.PluginName} {r.PluginVersion}: {r.Error.Code} {r.Error.Message} {r.BusinessData}");
}
```

Плагин-валидатор проверяет только операции, начатые другими плагинами:

```csharp
PluginContext.Notifications.BeforeOrderStorned.Subscribe(x =>
{
    if (x.initiatorPluginName == null)   // операция из UI фронта
        return OrderOperationVerdict.Allowed();
    return IsStornoAllowedFor(x.initiatorPluginName, x.order)
        ? OrderOperationVerdict.Allowed()
        : OrderOperationVerdict.Rejected(new OrderOperationVerdictError(1002, "Сторно этим плагином запрещено"));
});
```
