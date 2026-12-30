---
title: Контрагент в оплате заказа закрытой кассовой смены
layout: default
tags: v10 v10preview5
---

Начиная с API V10Preview5 в [`PastOrderPayment`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_PastOrderPayment.htm) добавлено свойство [`Counteragent`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_Data_Orders_PastOrderPayment_Counteragent.htm) — контрагент, на которого записана оплата в кредит. Если контрагента нет, например при оплате наличными или картой, свойство равно `null`.

Контрагента из оплаты можно передать в новый аргумент `counteragent` метода [`StornoPastOrderItems`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_StornoPastOrderItems.htm) (также добавлен в V10Preview5), чтобы записать возврат в кредит на того же контрагента.

Свойство заполняется:

* в оплатах заказов закрытых кассовых смен, которые возвращают методы [`GetPastOrder`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetPastOrder.htm), [`GetPastOrders`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetPastOrders.htm), [`GetPastOrdersBySum`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetPastOrdersBySum.htm) и [`GetPastOrdersByExternalNumber`](https://iiko.github.io/front.api.sdk/v10/html/M_Resto_Front_Api_IOperationService_GetPastOrdersByExternalNumber.htm);
* в событиях возврата товаров [`BeforePastOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforePastOrderStorned.htm) и [`PastOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_PastOrderStorned.htm) — контрагент, на которого записывается возврат.