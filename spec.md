# Специфікація — Lab 5: архітектура системи

Модель даних (Lab 1): https://github.com/tyshonka2/shop-er-model/pull/1
Вимоги (Lab 2): https://github.com/tyshonka2/shop-requirements/pull/1
Sequence (Lab 3): https://github.com/tyshonka2/shop-sequence/pull/1
Процес (Lab 4): https://github.com/tyshonka2/shop-process/pull/1

## Намір
Специфікація описує архітектуру системи бронювання товару компоненти(UI, API, сервіси, Data Access, бази даних), їхні інтерфейси, залежності, зовнішні інтеграції. Модель об'єднує попередні лабораторні: дані(Lab 1), вимоги(Lab 2), взаємодія(Lab 3), процеси(Lab 4). 

## Межа системи
- **Всередині** - веб-інтерфейс, API, сервіс бронювання, репозиторії, база даних всіх сутностей, надсилання повідомлення, авторизація.

- **Зовні** - клієнт, робітник, адміністратор(люди-актори), SMS-сервіс оператор.

## Модулі
### UI
- **ReservationUI** - веб-застосунок, через який клієнт бронює товар та отримує повідомлення, а робітник та адміністратор отримують повідомлення. Звідки: Lab 3 (учасник), Lab 2 (NFR-08 веб-застосунок). 
### API
- **ReservationAPI** - приймає HTTPS-запити від ReservationUI, перевіряє сесію користувача та передає запит до сервісу. звідки: Lab 2 (NFR-08), Lab 3 (`customerId` із сесії).
### Сервіси
- **ReservationService** - логіка бронювання(перевірка залишку, створення броні та позиції), через 60 хв перевіряє `set_aside_at` і, якщо порожнє, надсилає повідомлення адміністратору. Звідки: Lab 3 (учасник), Lab 2 (FR-01…FR-11).
- **NotificationService** - надсилання повідомлень. надсилає повідомлення одразу в `ReservationUI`, не зберігає. Звідки: Lab 4(повідомлення).
- **AuthService** - логіка авторизації, для робітника - логін та пароль, для клієнта - номер телефону та код з SMS(співпрацює з SMSGateway). Звідки: Lab 2(UC-01, NFR-01, NFR-02).
### Data Access
- **ReservationRepository** - доступ до броні та позиції. Звідки: Lab 3(учасники)
- **ProductRepository** - доступ то товару та цін. Звідки: Lab 3(учасники)
- **StockRepository** - доступ до залишку товару. Звідки: Lab 3(учасники)
- **CustomerRepository** - пошук клієнта за номером. Lab 2 (UC-01, NFR-01)
- **EmployeeRepository** - пошук робітника за логіном та паролем. Lab 2 (UC-01, NFR-02).

(Примітка **EmployeeRepository**: в Lab 1 логіна та пароля для робітника немає, це поясненно в Lab 2).
(Примітка: Усі репозиторії потребують `ShopDB` (читання й запис даних)).
### БД
- **ShopDB** - спільна база даних всього магазину, що зберігає всі сутності моделі Lab 1(`CUSTOMER`, `EMPLOYEE`, `PRODUCT`, `PICKUP_POINT`, `STOCK`, `RESERVATION`, `RESERVATION_ITEM`).
## Зовнішні інтеграції
- **SMSGateway** - сторонній SMS-сервіс для авторизації клієнта, з яким працює сервіс.
## Інтерфейси
Формат: інтерфейс — що містить; хто надає => хто потребує.

- `IReservationAPI` — HTTPS-запити: забронювати, увійти, підтвердити. ReservationAPI => ReservationUI.
- `IAuth` — вхід клієнта (SMS-код) і робітника (логін, пароль). AuthService => ReservationAPI.
- `IReservation` — створити бронь, підтвердити відкладання товарів(записати `set_aside_at`). ReservationService => ReservationAPI.
- `INotification` — надіслати повідомлення клієнту, робітнику, адміністратору. NotificationService => ReservationService, ReservationAPI.
- `IStock` — отримати й зменшити залишок. StockRepository => ReservationService.
- `IProduct` — отримати ціну товару. ProductRepository => ReservationService.
- `IReservationData` — зберегти бронь і позиції, зберегти підтвердження. ReservationRepository => ReservationService.
- `ICustomer` — знайти клієнта за номером телефону. CustomerRepository => AuthService.
- `IEmployee` — знайти робітника за логіном. EmployeeRepository => AuthService.
- `ISMS` — надіслати SMS. SMSGateway (зовнішній) => AuthService.
- `IPushNotification` — отримати повідомлення в інтерфейсі. ReservationUI => NotificationService.

