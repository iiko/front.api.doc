---
title: Возврат в кредит на контрагента в StornoPastOrder и StornoPastOrderItems
layout: default
tags: v10 v10preview5
---

Начиная с API V10Preview5 возврат товаров и заказов закрытых кассовых смен типом оплаты "В кредит" через API проводится в кредит на контрагента, если контрагент известен. Раньше возврат типом оплаты в кредит проводился как возврат по карте, без контрагента.

### Возврат товаров

В метод [`StornoPastOrderItems`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_StornoPastOrderItems.htm) добавлен необязательный аргумент `counteragent` — контрагент, на которого нужно записать возврат в кредит. Он используется только для типов оплаты с [`Kind`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Payments_IPaymentType_Kind.htm)` == PaymentTypeKind.Credit`.

```cs
PluginContext.Operations.StornoPastOrderItems(
    items,
    creditPaymentType,
    removalType,
    section,
    orderType,
    PluginContext.Operations.GetDefaultCredentials(),
    counteragent: counteragent);
```

Если контрагент не передан, удалён или не подходит типу оплаты, возврат в кредит записывается по карте без контрагента. При этом iikoFront не проверяет, что исходная оплата была записана на переданного контрагента.

Если плагину известен номер закрытого заказа, контрагента можно взять из его оплат: получить заказ методом [`GetPastOrders`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetPastOrders.htm) и найти в [`PastOrder.Payments`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Orders_PastOrder_Payments.htm) оплату с заполненным [`Counteragent`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Orders_PastOrderPayment_Counteragent.htm).

### Возврат заказа

В метод [`StornoPastOrder`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_StornoPastOrder.htm) передавать контрагента не нужно: iikoFront берёт его из исходного заказа, но при условии, что в заказе ровно одна оплата в кредит (предоплаты не учитываются) и возврат выполняется тем же типом оплаты. Иначе возврат в кредит записывается по карте без контрагента.

### См. также

* [Возврат товаров и заказов закрытых кассовых смен]({{ site.baseurl }}{% post_url 2023-03-22-storno-past-order %})
* [Контрагент в оплате заказа закрытой кассовой смены]({{ site.baseurl }}/2026/12/30/counteragent-in-pastorderpayment.html)
