# Специфікація архітектури системи (Lab5)

## 1. Мета та інтеграція попередніх моделей
Архітектура об'єднує всі попередні моделі проєкту в єдину компонентну структуру:
- Модель даних (ЛР1): сутності `User`, `Product`, `Order`, `Order_Item` ізольовані в реляційній БД та доступні лише через шар `Data Access`.
- Вимоги та прецеденти (ЛР2): реалізація `UC-1` (аутентифікація), `UC-2` (оформлення замовлення напряму без кошика згідно з `ADR-0001`), `UC-3` (оплата) та розрахунок акційних знижок (`REQ-4`).
- Взаємодія (ЛР3): збереження учасників та контрактів із `sequences.puml` (`StorefrontUI`, `OrderService`, `CatalogService`, `PaymentGateway`).
- Поведінка та процес (ЛР4): підтримка ідемпотентної обробки платежів (`Processing`), обробки таймаутів шлюзу та паралельного надсилання чека після підтвердження транзакції.

## 2. Межа системи
До внутрішнього контуру системи E-Commerce належать клієнтський інтерфейс, API Gateway, бізнес-сервіси, шар доступу до даних та основна БД.
Зовнішні сервіси знаходяться поза межею системи та підключаються через `required`-інтерфейси:
- PaymentGateway - зовнішній еквайринг для автор. платежів (`authorizePayment`).
- Email/SMS Provider - зовнішній шлюз доставки квитанцій та сповіщень про статус замовлення.
- OAuth/Identity Provider - зовнішній сервіс аутентиф. користувачів (`UC-1`).

## 3. Компоненти та інтерфейси

| Шар | Компонент | Provided-інтерфейси | Required-інтерфейси | Трасування |
|---|---|---|---|---|
| Presentation | `StorefrontUI` | - (інтерфейс користувача) | `IStorefrontAPI` | ЛР2 (`UC-1..3`), ЛР3 (`StorefrontUI`) |
| Gateway | `APIGateway` | `IStorefrontAPI` | `IAuthService`, `ICatalogService`, `IOrderService` | Маршрутизація та валідація запитів |
|Business Logic | `AuthService` | `IAuthService` | `IOAuthProvider`, `IUserRepository` | ЛР2 (`UC-1`) |
| Business Logic | `CatalogService` | `ICatalogService` | `ICatalogRepository` | ЛР2 (`REQ-4`), ЛР3 (`validateStockAndPrices`, `decrementProductStock`) |
| Business Logic | `OrderService` | `IOrderService` | `IOrderRepository`, `ICatalogService`, `IPaymentGateway`, `INotificationService` | Лр3 (`submitOrder`, `initiatePayment`), ЛР4 (`fork/join`) |
| Business Logic | `NotificationService` | `INotificationService` | `IMessagingProvider` | ЛР4 (паралельна гілка відправки чека) |
| Data Access | `UserRepository`/`CatalogRepository`/`OrderRepository` | `IUserRepository`, `ICatalogRepository`, `IOrderRepository` | `ISQLConnection` | ЛР1 (таблиці `User`, `Product`, `Order`, `Order_Item`) |
| Persistence | `PostgreSQL Database` | `ISQLConnection` | - | ЛР 1 (схема БД та цілісність даних) |
