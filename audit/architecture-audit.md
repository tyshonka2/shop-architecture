# Аудит — Lab 5

## 1. Діаграма ↔ spec ↔ Lab 1–4

| # | Що не так | Джерело | Важливість |
|---|-----------|---------|------------|
| 1 | Повідомлення ніде не зберігаються, але UI «отримує нові повідомлення» | spec ↔ діаграма ↔ Lab 1 | висока |
| 2 | Підтвердження робітника ніде не зберігається; у моделі Lab 1 немає поля чи статусу «відкладено» | spec ↔ Lab 1 ↔ Lab 4 | висока |
| 3 | Неправильне «звідки» NotificationService (Lab 3 SC-02, SC-03) | spec ↔ Lab 3 | висока |
| 4 | Немає полів для входу робітника в `EMPLOYEE` | spec ↔ Lab 1 (відомо з Lab 2) | середня |
| 5 | Залежність від БД без інтерфейсу | діаграма | низька |
| 6 | ReservationService не викликає AuthService | діаграма | низька |
| 7 | Один UI для всіх ролей | діаграма | низька |
| 8 | Розміщення інтерфейсів | діаграма | низька |

## 2. Топ-3 виправлення
Spec виправлено одним комітом для всіх трьох: `7cfa7c6`

### Розбіжність #1 — повідомлення ніде не зберігаються
- **Що було:** `INotification` і `IReservationAPI` містили «отримати
  нові повідомлення», але NotificationService не має репозиторію,
  а в моделі Lab 1 немає сутності для повідомлень.
- **Рішення:** повідомлення — тригер (push), не зберігаються.
- **Виправлення spec:** прибрано «отримати нові повідомлення»; додано
  `IPushNotification` (надає ReservationUI, потребує NotificationService)
- **Виправлення діаграми:** → коміт `6085ced`
- **Промпт:** `ai/ai-work-log.md` → Prompt 3, п.2; знахідка 1

### Розбіжність #2 — підтвердження робітника не зберігається
- **Що було:** `IReservation` містив «підтвердити відкладання», але
  в моделі Lab 1 немає поля чи статусу «відкладено». Без нього система
  не знає, чи повідомляти адміністратора через 60 хв (Lab 4).
- **Рішення:** поле `RESERVATION.set_aside_at` (статус лишається
  `accepted`) — розширення моделі Lab 1.
- **Виправлення spec:** підтвердження записує `set_aside_at`;
  ReservationService через 60 хв перевіряє поле
- **Виправлення діаграми:** → коміт `9bffa2f`
- **Промпт:** `ai/ai-work-log.md` → Prompt 3, п.3; знахідка 2

### Розбіжність #3 — неправильне «звідки» NotificationService
- **Що було:** у spec «Lab 3 (SC-02, SC-03)», але там відмова клієнту —
  це відповідь ReservationService у ReservationUI, а не повідомлення.
- **Виправлення spec:** «звідки: Lab 4»
- **Виправлення діаграми:** не потрібне («звідки» на діаграмі не видно)
- **Промпт:** `ai/ai-work-log.md` → Prompt 3; знахідка 4

## 3. Решта
- #4 — зафіксовано в аудиті Lab 2; модель Lab 1 доповню після перевірки.
- #5–#8 — залишено без змін (див. «Мої рішення» Prompt 3, п.1, 4–6).

## 4. Трасування компонентів до Lab 1–4

| Компонент | Lab 1 (дані) | Lab 2 (вимоги) | Lab 3 (взаємодія) | Lab 4 (процес) |
|---|---|---|---|---|
| ReservationUI | — | актори, NFR-08 (веб-застосунок) | учасник ReservationUI | доріжки Клієнт, Робітник, Адміністратор |
| ReservationAPI | — | NFR-08 (HTTPS) | `customerId` із сесії (окремо не показаний — уточнення) | — |
| AuthService | — | UC-01, NFR-01, NFR-02 | передумова: вхід (UC-01) | передумова: вхід |
| ReservationService | — | FR-01…FR-11 | учасник ReservationService, транзакція | кроки 2–4, відкат, перевірка через 60 хв |
| NotificationService | — | — | — | повідомлення (fork, крок 5) |
| ReservationRepository | `RESERVATION`, `RESERVATION_ITEM` (+ `set_aside_at` — розширення) | — | учасник | — |
| ProductRepository | `PRODUCT` | — | учасник | — |
| StockRepository | `STOCK` | — | учасник | перевірка залишку |
| CustomerRepository | `CUSTOMER.phone_number` | UC-01, NFR-01 | — | — |
| EmployeeRepository | `EMPLOYEE` (⚠ немає полів для входу) | UC-01, NFR-02 | — | — |
| ShopDB | усі сутності | — | одна транзакція | одна транзакція |
| SMSGateway (зовн.) | — | NFR-01 (SMS-код) | — | — |

**Залежності:**
- ReservationUI → ReservationAPI — Lab 2 NFR-08, Lab 3 (UI → сервіс через API);
- ReservationAPI → AuthService — Lab 2 (`include` UC-01);
- ReservationAPI → ReservationService — Lab 3 (`createReservation`), Lab 4 («Підтвердити»);
- ReservationService → репозиторії — Lab 3 (виклики `getStockQuantity`, `getPrice`, `saveReservation`…);
- ReservationService → NotificationService — Lab 4 (fork після створення броні);
- NotificationService → ReservationUI (push) — Lab 4 (отримання повідомлень у доріжках);
- AuthService → CustomerRepository, EmployeeRepository, SMSGateway — Lab 2 (NFR-01, NFR-02).

`PICKUP_POINT` не має репозиторію: використовується лише `pickupPointId` (як у Lab 3).

## 5. Межа системи
- **Всередині:** ReservationUI, ReservationAPI, три сервіси, п'ять
  репозиторіїв, ShopDB.
- **Зовні:** актори (клієнт, робітник, адміністратор) і SMSGateway.
- SMSGateway не є актором (Lab 2: зовнішня система — актор, лише якщо
  сама ініціює взаємодію), тому на діаграмі він — зовнішня інтеграція.

## 6. Інтерфейси provided/required
Визначено 11 інтерфейсів. Кожен provided-інтерфейс має щонайменше
одного споживача, кожен required — постачальника. Залежність
репозиторіїв від ShopDB показано прямими стрілками (рішення Prompt 3, п.1).