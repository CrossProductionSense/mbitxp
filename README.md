> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# ADSync (FunPay Auto-Delivery Sync) — plugin for FunPay Cardinal

Keeps the same content in FunPay's built-in auto-delivery (the “secrets”/products field in the lot itself) across several lots at once — via synchronization groups.

> ⚙️ For **FunPay Cardinal v0.1.17 and newer**. Telegram command: **`/adsync`**.

## Why this is useful

The same product pool is often sold from several lots (different games/subcategories). The problem with FunPay's built-in auto-delivery:

- A purchase on lot A → FunPay removes the product **only from lot A** → the product remains on lots B and C and **can be sold a second time** (a double sale = negative review/refund).
- You restock products on one lot through the website → they are missing from the other lots until you add them manually.

**ADSync reduces this risk:** lots are combined into a group with a shared product list. A sale on any lot removes the product from all the others; a restock in one place spreads across the entire group.

## Features

- 🔗 **Synchronization groups** — each has its own set of lots and a shared product list.
- ⚡ **Sync on sale event** — triggered by a new order event for a lot in the group (without waiting for the scheduled check).
- ⏱ **Periodic check** (default 60 sec., configurable 30–900) — catches changes made manually through the FunPay website.
- 🧠 **Smart merge**: anything missing from at least one lot in the group is treated as sold/deleted and removed from all; anything added to at least one lot is added to all. Works correctly even if, within one interval, changes happened on several lots at once (a sale here + a restock there).
- 🎮 **Adding lots via the menu**: ✅ — in the group, ⬜ — add, 🔒 — already in another group (a lot cannot be in two groups). When a lot is added, its products are immediately replaced with the group's shared list.
- 🥇 **First lot of the group is the source**: when a group is created, its products are taken from the first lot (safe; nothing is “merged” on the first pass).
- 🖐 **Manual sync** — the “🔄 Синхронизировать сейчас” button with a detailed report in chat.
- 🔔 **Notifications only about real changes** (no spam): how many products there are now, what was removed/added, and how many lots were updated.
- ⚠️ **Diagnostics**: a warning about lots in the group that do not have FunPay built-in auto-delivery enabled.
- 🛡 **Protection against restoring sold products**: a SHA-256 log is saved before lots are modified. A read/save error, a repeated pass, or a restart does not turn a known sold copy into a restock.
- 🔒 The periodic check, order processing, and settings changes run sequentially. Before writing, the lot is re-read; after writing, the result is verified.
- 📭 When stock is empty, lots are taken off sale; errors for specific lots are visible in the report. After restocking, enable the lots manually.
- 💾 All settings are stored in `storage/plugins/ad_sync/settings.json`.

## How it works

1. Create a group (`/adsync` → ➕ Создать группу) and add lots to it.
2. The first added lot sets the group's initial product list.
3. After that, ADSync monitors the group:
   - a **sale** on any lot → the sold product is removed from all lots in the group (immediately after the order + on schedule);
   - a **restock/edit** of products on any lot (via the FunPay website) → changes spread across the entire group;
   - changes are recorded in a “base snapshot,” so the plugin understands exactly what changed, even if changes happened on several lots at the same time.
4. Every real change triggers a Telegram notification.

## Installation

1. Download `ad_sync.py` from Releases (or copy the file).
2. Положите его в папку `plugins/` вашего FunPay Cardinal:
   ```
   FunPayCardinal/
   └── plugins/
       └── ad_sync.py
   ```
3. Перезапустите Кардинал — плагин появится в списке (Telegram → ⚙️ → 🧩 Плагины).

## Использование

| Действие | Как |
|---|---|
| Открыть меню | `/adsync` |
| Создать группу | ➕ Создать группу |
| Добавить/убрать лоты | 🎮 Лоты группы → нажать на лот (✅/⬜/🔒) |
| Синхронизировать вручную | 🔄 Синхронизировать сейчас (отчет придет в чат) |
| Вкл/выкл группу | ✅/⛔ на странице группы |
| Переименовать группу | ✏️ Переименовать |
| Интервал проверки | ⏱ Интервал (30–900 сек., по умолчанию 60) |
| Удалить группу | 🗑 Удалить группу (лоты и их товары не пострадают) |

## Тонкости и ограничения

- Синхронизируется только **содержимое** поля автовыдачи (список товаров). При пустом остатке плагин также выключает активность лота. Флаг «автовыдача включена» у лотов плагин не переключает — включите его на лотах сами (при выключенном флаге будет предупреждение ⚠️).
- Лот может состоять **только в одной группе**.
- При добавлении лота в группу его текущие товары **заменяются** общим списком группы — если на лоте было что-то ценное, сначала перенесите это на лоты группы.
- Удаление лота из группы не меняет его товары — он остаётся с текущим списком.
- Товары сравниваются **посимвольно** (строки должны совпадать); порядок в общем списке сохраняется как в базовом срезе, новые товары добавляются в конец.
- Между покупкой и синхронизацией других лотов есть небольшое окно (секунды): заказ обрабатывается почти мгновенно, но абсолютно гарантировать отсутствие двойной продажи при одновременных покупках на разных лотах группы невозможно — это ограничение самого FunPay.
- Плагин читает поля лотов группы каждые N секунд. Изменяемые лоты перечитываются перед записью и после неё. При изменении остатка во время прохода выполняются до трёх попыток пересчёта.
- Проданные/удалённые строки нельзя снова добавить в ту же группу как новый товар: их отпечатки остаются в `removed_hashes`. Новые уникальные товары добавляются как прежде. Не удаляйте журнал для устранения ошибки синхронизации.
- Если Cardinal не определил ID лота заказа (например, последний товар уже исчез из профиля), проверяются все включённые группы.
- Повреждённые настройки и ошибки записи на диск останавливают операцию; пустые настройки поверх них не создаются. Один экземпляр Cardinal должен управлять этими группами.
- Плагин не исправляет уже состоявшуюся двойную выдачу и не может распознать товар, историю продажи которого версия 1.0.0 уже потеряла. При обновлении проверьте остатки по заказам. Для строгой защиты от одновременных покупок нужен единый склад с выдачей через сервер, а не копии товаров во встроенной автовыдаче нескольких лотов.

## Разработка / тесты

В репозитории есть 72 проверки прежних функций и 14 регрессионных тестов остатков. Они используют подмену FunPay и не создают реальные заказы.

```bash
python -m pip install -r requirements-dev.txt
python tests_plugin_ad_sync.py
python -m pytest test_stock_safety.py -q
python -m ruff check .
```

Дополнительно `tools/check_cardinal_loader.py` проверяет настоящий загрузчик Cardinal и сериализацию пустой автовыдачи через FunPayAPI. Для запуска нужны зависимости Cardinal и переменная `CARDINAL_SOURCE` с путём к его исходникам.

## Обновление до 1.0.1

Замените `plugins/ad_sync.py` файлом из [релиза 1.0.1](https://github.com/yungspiderq/FPC-ADSync/releases/tag/v1.0.1) и перезапустите Cardinal. Существующие группы сохраняются; удалять `storage/plugins/ad_sync` не нужно. Откройте `/adsync` и выполните ручную синхронизацию. Проверьте предупреждения о недоступных лотах.

## Структура настроек

`storage/plugins/ad_sync/settings.json`:

```json
{
  "interval": 60,
  "groups": [
    {
      "id": 1,
      "name": "Аккаунты Steam",
      "enabled": true,
      "lots": [12345678, 23456789],
      "baseline": ["acc1:pass1", "acc2:pass2"],
      "removed_hashes": [],
      "last": {"ts": 1700000000.0, "changed": 2, "total": 2, "no_ad": []}
    }
  ]
}
```

## Автор

**yungspider** — [github.com/yungspiderq](https://github.com/yungspiderq)

## Лицензия

MIT


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
