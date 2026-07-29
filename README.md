# rpl-var-data

База судейских решений Российской Премьер-Лиги для проекта «Народный VAR».

## Формат данных

JSON-файл в `data/tour_01_raw.json` (один тур на файл, обновляется после каждого среза).

### Структура верхнего уровня

```json
{
  "_attribution": { "produced_by": "...", "parent_agent": "..." },
  "meta": {
    "league": "Альфа-Банк РПЛ",
    "season": "2026/27",
    "tour": 1,
    "version": "4.0-ifab-references",
    "version_date": "2026-07-27T18:42:00+03:00",
    "version_id": "4.0-2026-07-27"
  },
  "standings_after_tour": { ... },
  "matches": [ ... ],
  "analytics": { ... }
}
```

## Подключение лендинга

**Основной URL (raw):**
```
https://raw.githubusercontent.com/create-mo/rpl-var-data/main/data/tour_01_raw.json
```

**Для лендинга:**
```javascript
const DATA_URL = 'https://raw.githubusercontent.com/create-mo/rpl-var-data/main/data/tour_01_raw.json';

async function loadData() {
  try {
    const r = await fetch(DATA_URL);
    return await r.json();
  } catch (e) {
    // fallback на локальный JSON внутри сайта
    return await fetch('/fallback.json').then(r => r.json());
  }
}
```

## Версионирование

Каждый коммит — новый срез. `meta.version_date` показывает ISO дату последнего обновления. Используй это поле чтобы показывать «Обновлено» на лендинге.

## Источники

- ESPN API: голы, минуты, статистика
- championat.com: судьи, составы, карточки
- rfs.ru: разборы ЭСК (Экспертно-Судейской Комиссии)
- ru.wikipedia.org: таблица, статистика тура
- Telegram-каналы РПЛ: экспертные мнения

## Лицензия

Данные собраны из открытых источников. Проект «Народный VAR» — гражданская инициатива по контролю судейства.