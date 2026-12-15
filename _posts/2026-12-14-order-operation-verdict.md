---
title: Новые события и новый тип результата обработчиков событий перед операциями с заказом
layout: default
tags: v10 v10preview4
---

Начиная с API V10Preview4 в [`INotificationService`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_INotificationService.htm) добавлены 3 новых события: [`BeforeOrderSplittedByCashRegisters`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderSplittedByCashRegisters.htm) (разделение заказа по ФР и системам налогообложения), [`BeforeOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderStorned.htm) (сторнирование закрытого заказа), [`BeforePastOrderStorned`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforePastOrderStorned.htm) (возврат товаров).

Одновременно с этим изменился контракт у пяти уже имеющихся в `INotificationService` событий: 
[`BeforeOrderBill`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderBill.htm) (пречек),
[`BeforeOrderBillWithOrderId`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderBillWithOrderId.htm) (пречек), [`BeforeProceedOrderPayment`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeProceedOrderPayment.htm) (оплата), [`BeforeOrderClose`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeOrderClose.htm) (закрытие заказа после оплаты), [`BeforeDeleteOrder`](https://iiko.github.io/front.api.sdk/v10/html/P_Resto_Front_Api_INotificationService_BeforeDeleteOrder.htm) (удаление заказа).

3 новых и 5 имевшихся событий теперь работают по новой схеме: обработчик события получает данные плагина, который начал операцию через API, и возвращает результат нового типа [`OrderOperationVerdict`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Data_Orders_OrderOperationVerdict.htm): разрешить или запретить операцию с заказом. Если обработчик операцию запретил, метод API, которым плагин начал операцию, бросает [`OrderOperationRejectedException`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_Exceptions_OrderOperationRejectedException.htm) с отказами всех запретивших плагинов.
Если операцию начал кассир в интерфейсе фронта, обработчик получает в параметрах плагина-инициатора `null`, отказ блокирует операцию во фронте, а кассир видит текст отказа. Иначе на экране оплаты — текст отказа не отображается, но сообщение кассиру обработчик может вывести сам через [`IViewManager`](https://iiko.github.io/front.api.sdk/v10/html/T_Resto_Front_Api_UI_IViewManager.htm) из аргументов события.

Остальные события `INotificationService` остались без изменения.

При этом исключение [`OperationCanceledException`](https://learn.microsoft.com/en-us/dotnet/api/system.operationcanceledexception) с пустым сообщением, брошенное обработчиком одного из этих 8 событий, теперь также запрещает операцию, в том числе у обработчиков 5 уже имевшихся событий на старых версиях API. А тип [`BeforeProceedOrderPaymentOperationException`](https://iiko.github.io/front.api.sdk/v9/html/T_Resto_Front_Api_Exceptions_BeforeProceedOrderPaymentOperationException.htm) удалён из V10: при отказе в оплате (`BeforeProceedOrderPayment`) методы V10 бросают `OrderOperationRejectedException`.

Подробности про новую схему работы с указанными событиями можно прочитать в статье [«Как работать с результатом обработчиков событий перед операциями с заказом»](https://iiko.github.io/front.api.doc/v10/ru/OrderOperationVerdict.html).
