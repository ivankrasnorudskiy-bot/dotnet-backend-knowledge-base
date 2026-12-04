#officer

# ASP.NET Core SignalR

**SignalR** — библиотека ASP.NET Core для обмена сообщениями с подключёнными клиентами в реальном времени. Сервер может отправлять обновления по мере их появления. Это полезно для чатов, совместной работы и панелей с меняющимися показателями. **Хаб** задаёт методы, доступные клиентам, и позволяет серверу адресовать сообщение одному соединению, пользователю или группе. [Обзор ASP.NET Core SignalR](https://learn.microsoft.com/aspnet/core/signalr/introduction)

## Хаб и адресация

Хаб предоставляет методы для вызова клиентом. В приложении регистрируют `builder.Services.AddSignalR()`, а после сборки сопоставляют маршрут `app.MapHub<OrdersHub>("/hubs/orders").RequireAuthorization()`. В примере настроена аутентификация, у пользователя есть стабильный идентификатор для `UserIdentifier`.

```csharp
using Microsoft.AspNetCore.SignalR;

public sealed class OrdersHub : Hub
{
    public Task Echo(string text) =>
        Clients.Caller.SendAsync("EchoReceived", text);
}

public sealed class OrderNotifications(IHubContext<OrdersHub> hub)
{
    public Task StatusChanged(string ownerId, int orderId, string status) =>
        hub.Clients.User(ownerId).SendAsync("OrderStatusChanged", orderId, status);
}
```

Клиент регистрирует обработчик `OrderStatusChanged`, запускает соединение и может вызвать метод хаба, например `Echo`. При обновлении заказа сервис передаёт в `StatusChanged` идентификатор владельца из данных заказа. `Clients.User` адресует событие всем активным соединениям пользователя, например браузеру и телефону. Для нескольких подписчиков используют группы. Перед включением соединения в группу заказа сервер проверяет право пользователя его видеть.

## Транспорт, масштабирование и разрывы

При обычном согласовании SignalR выбирает совместимый транспорт. WebSockets поддерживает двустороннюю связь. При ограничениях сети или клиента доступны Server-Sent Events и Long Polling. Код хаба сохраняет тот же интерфейс.

На нескольких экземплярах приложения соединение пользователя может обслуживать другой сервер. Redis backplane передаёт сообщения между экземплярами, а Azure SignalR Service может взять соединения на себя. При собственном размещении с согласованием транспорта обычно требуется привязка запросов соединения к одному экземпляру.

Разрыв сети возможен и при успешном вызове `SendAsync`. Для заказа состояние сохраняют в БД, а после переподключения клиент запрашивает актуальную версию. Для редких обновлений, где допустима задержка, периодический HTTP-запрос проще.

[Масштабирование SignalR](https://learn.microsoft.com/aspnet/core/signalr/scale)
