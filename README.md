# Онлайн-магазин з бронюванням (click & reserve) — архітектура (Lab 5)

Модель даних (Lab 1): https://github.com/tyshonka2/shop-er-model/pull/1
Вимоги (Lab 2): https://github.com/tyshonka2/shop-requirements/pull/1
Sequence (Lab 3): https://github.com/tyshonka2/shop-sequence/pull/1
Процес (Lab 4): https://github.com/tyshonka2/shop-process/pull/1

## Про що
Ця робота описує архітектуру системи бронювання товару компоненти, їхні інтерфейси, залежності, зовнішні інтеграції. UI, API, сервіси, Data Access, бази даних - 5 шарів та 11 компонентів всередині та одна інтеграція SMS-Gateway зовні. Модель об'єднує попередні лабораторні: дані(Lab 1), вимоги(Lab 2), взаємодія(Lab 3), процеси(Lab 4).

## Структура репозиторію
- `spec.md` — модулі, межа системи, зовнішні інтеграції, інтерфейси
- `architecture/components.puml` + `.png` — компонентна діаграма (PlantUML) і рендер
- `audit/architecture-audit.md` — аудит: топ-3, трасування до Lab 1–4, межа системи, інтерфейси
- `adr/0001-separate-services.md` — ключове рішення
- `ai/ai-work-log.md` — слід роботи з AI
- `DEFENSE.md` — точка входу для рев'ю

## Діаграма
![Компонентна діаграма](architecture/components.png)
