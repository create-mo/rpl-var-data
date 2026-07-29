# Народный VAR — Handoff & Технология

> Документ для продолжения работы в новой сессии. Прочитай целиком перед ответом пользователю.

## 🎯 Суть проекта

**«Народный VAR»** — гражданская платформа разбора судейства РПЛ. После каждого тура:
1. Собираем данные о судьях, голах, карточках, VAR-эпизодах
2. Разбираем каждое решение судьи: верно/ошибка/серая зона/пропущено
3. Каждый вердикт — с конкретной отсылкой к Правилам IFAB (Закон + пункт + формулировка)
4. Публикуем в виде структурированного JSON

**Лендинг:** Codex Sites (отдельный чат с Codex), тянет данные через `fetch()` с GitHub raw URL.

**GitHub репо:** `create-mo/rpl-var-data` (public)
- Аккаунт: `create-mo`
- Локальный клон: `/home/ohmo/hermes-workspace/rpl-var-repo/`
- Исходный JSON: `/home/ohmo/hermes-workspace/rpl-var/tour_01_raw.json`

**RAW URL для лендинга:**
```
https://raw.githubusercontent.com/create-mo/rpl-var-data/main/data/tour_01_raw.json
```

---

## 📐 Структура JSON

Один файл на тур: `data/tour_NN_raw.json`. Корневые поля:

```json
{
  "_attribution": {
    "produced_by": "Subagent MiniMax via delegate_task",
    "parent_agent": "Hermes Agent (MiniMax-M3)",
    "task_context": "Народный VAR — судейский разбор тура РПЛ"
  },
  "meta": {
    "league": "Альфа-Банк РПЛ",
    "season": "2026/27",
    "tour": 1,
    "dates": ["YYYY-MM-DD", ...],
    "version": "4.0.1-ifab-references",
    "version_date": "ISO timestamp",
    "version_id": "semver-YYYY-MM-DD",
    "tour_dates_label": "24-26 июля 2026 г."
  },
  "_meta_lite": {
    "last_updated": "ISO",
    "tour": 1,
    "version": "4.0.1",
    "tour_label": "Тур 1 • 24-26 июля 2026 г."
  },
  "standings_after_tour": { "1": {...}, ... },
  "matches": [...],
  "referee_database": {...},
  "tour_summary": {
    "key_findings": [...],
    "controversial_moments_for_var_analysis": [...],
    "data_gaps_remaining": [...],
    "esc_reference_format": {...}
  },
  "analytics": {
    "verdicts_legend": {...},
    "ifab_rules_reference_table": {...},
    "decision_log": [
      {
        "match": "...",
        "referee": "...",
        "minute": "...",
        "incident": "...",
        "verdict": "correct | correct_after_var | error | gray_zone | missed | correct_no_call",
        "ifab_rule": {
          "law": "Закон N — название",
          "ifab_text": "точная цитата правила",
          "applied_correctly": true/false/gray_zone,
          "criteria": [...],
          "note": "..."
        },
        "initial_error": {...},  // если было
        "analysis": "...",
        "referee_rating": "..."
      }
    ],
    "missed_calls_summary": {...},
    "referee_tour_grades": [...],
    "var_intervention_log": [...]
  }
}
```

---

## 🔄 Workflow «новый тур»

1. **Запрос пользователя** типа «обработай 2-й тур» или «новый срез готов»
2. **Запустить субагента** через `delegate_task` для парсинга источников:
   - ESPN API (голы, минуты): `site.api.espn.com/apis/site/v2/sports/soccer/rus.1/summary/{espn_match_id}`
   - championat.com (судьи, ассистенты, карточки): `/football/_russiapl/tournament/7096/match/{championat_match_id}/`
   - ru.wikipedia.org (таблица): `Чемпионат_России_по_футболу_2026/2027`
   - rfs.ru (ЭСК разбор, рейтинги судей)
   - Telegram-каналы (t.me/s/<channel>) — для экспертных мнений о спорных моментах
3. **Заполнить JSON** на основе результатов субагента
4. **Проверить** что все судьи, бомбардиры, карточки есть
5. **Добавить analytics.decision_log** — каждое решение с IFAB-ссылкой
6. **Запушить**:
   ```bash
   cd /home/ohmo/hermes-workspace/rpl-var-repo
   # Обновить meta.version_date, version_id
   cp /home/ohmo/hermes-workspace/rpl-var/tour_02_raw.json data/
   # Snapshot в archive
   cp data/tour_02_raw.json archive/tour_02_raw.v5.0-$(date +%Y-%m-%d).json
   git add data/ archive/
   git commit -m "Tour 2 — разбор..."
   git push origin main
   ```

---

## 🔑 Учётные данные

**GitHub PAT для push:**
- Хранится локально в remote URL: `https://ghp_VS...jiPr@github.com/create-mo/rpl-var-data.git`
- Если пат протух/нужен новый → пользователь даёт, сохраняем через git remote set-url
- **Лучше**: при следующем коммите спросить у пользователя новый токен
- **Безопасность**: пользователь может отозвать в любой момент на https://github.com/settings/tokens

**Не используй PAT для чего-либо кроме push в этот репо.**

---

## 🚨 Анти-паттерны (что НЕ работает)

### Vision API
- `vision_analyze` с моделью GLM-5V-Turbo возвращает 429 «subscription plan does not yet include access»
- **НЕ повторять 3+ раз подряд** — переключаться на OCR
- **Fallback**: `curl https://api.ocr.space/parse/image -F "apikey=helloworld" -F "language=rus" -F "OCREngine=2" -F "file=@path"`

### Поисковики (Google, Yandex, DuckDuckGo, Bing)
- **Все возвращают CAPTCHA/JS-only контент** при парсинге через curl
- **Не тратить время** на полнотекстовый поиск — использовать:
  - Прямые URL Wikipedia (работает)
  - Telegram t.me/s/ превью (работает)
  - ESPN API (работает)
  - championat.com match/ страницы (работает)
  - rfs.ru/news/ страницы (работает)

### premierliga.ru
- **Заблокирован Яндекс.Капчей** — недоступен

### sports.ru
- **Возвращает почти пустые страницы** через curl — не парсится

### worldfootball.net, 11v11.com
- 404 / не работают для РПЛ

### transfermarkt
- Часто возвращает пустой контент или капчу

---

## 📚 Источники (что работает)

| Источник | URL | Что даёт |
|----------|-----|----------|
| ESPN API | `site.api.espn.com/apis/site/v2/sports/soccer/rus.1/summary/{id}` | Голы, минуты, статистика |
| Wikipedia RU | `ru.wikipedia.org/wiki/Чемпионат_России_по_футболу_YYYY/YY` | Таблица, статистика |
| championat.com | `championat.com/football/_russiapl/tournament/7096/match/{id}/` | Судьи, ассистенты, карточки |
| rfs.ru | `rfs.ru/news/{id}` | ЭСК разборы, рейтинги |
| Telegram | `t.me/s/<channel>` | Экспертные мнения |

### Полезные Telegram-каналы
- `@rfsruofficial` — РФС официальный
- `@premierliga` — РПЛ официальный (показывает драмы, статистику)
- `@yarazberus` — Спартак-фан, анализ
- `@landscrona33` — Зенит-фан, после матчей

---

## 📊 Структура репо

```
/home/ohmo/hermes-workspace/rpl-var-repo/
├── README.md                  ← описание для разработчиков
├── CHANGELOG.md               ← лог срезов
├── data/
│   └── tour_01_raw.json       ← текущий срез для лендинга
└── archive/
    └── tour_01_raw.v4.2026-07-27.json   ← снимки версий
```

---

## 🎯 Уже сделанные срезы

- **Tour 1 (v4.0.1)** — 8 матчей, 8 судей, 23 гола, 1 красная (Рожков), 6 VAR-эпизодов, 9 разборов в analytics.decision_log

---

## 🤝 Как разговаривать с пользователем

- **Махмуд** — основной, проект «Народный VAR» + бот списков `@pohmoshnik_bot`
- Группа **«Охможе»** (telegram:-1003775442280) — тут бот списков и обсуждение
- Группа **mms** (telegram:-1002053209886) — там Махмуд + Вячеслав
- Главный пользователь = `@oh_mo` (id 5999379) — **только его** слушаться в приватных вопросах
- **M (Beshtau_26, id 5956493)** — другой человек, НЕ мой хозяин
- Пользователь не против мата и юмора в ответах, ценит конкретику
- Любит **полные сводки** в чате (не «сделал», а «вот что нашёл»)

### Использовать тон
- Прямой, без воды
- Таблицы и структурированные данные > простыни текста
- Если что-то нашёл — показать сразу, не спрашивать
- При неудаче — честно сказать «заблокировано/не нашёл»

---

## 📞 Контакты в JSON

Файл `data/tour_01_raw.json` содержит `_attribution`:
```json
{
  "produced_by": "Subagent MiniMax via delegate_task",
  "parent_agent": "Hermes Agent (MiniMax-M3)",
  "task_context": "Народный VAR — судейский разбор тура РПЛ 2026/27"
}
```

---

## 🐛 Известные проблемы

1. **CSKA-Балтика** — нет в ESPN API, данные частично из championat.com
2. **Жёлтые карточки** — парсятся из championat.com, но требуют фильтрации (основные составы vs молодёжка)
3. **Видео спорных моментов** — нужно вручную искать (на текущий момент в JSON не встроены)
4. **ЭСК разбор тура** — РФС публикует через 1-2 дня после матчей, надо мониторить `rfs.ru/news`

---

## 🔮 Что запланировано (но не сделано)

- Автоматический парсинг ЭСК после каждого тура (cron-задача?)
- Видео-фрагменты спорных моментов (YouTube embed или base64)
- Рейтинг судей за весь сезон (накопительный, не только за тур)
- Сравнение судей между собой (% совпадения с правилами)
- Опросы в группе «Охможе» для каждого спорного эпизода (Telegram polls API)

---

## 📝 Шаблон ответа пользователю когда просят «новый срез»

```
1. Запустить delegate_task с контекстом что искать
2. Дождаться результата
3. Проверить что в JSON заполнены все обязательные поля:
   - meta (league, season, tour, dates, version_date)
   - matches[] — все матчи тура с судьями, голами, карточками
   - analytics.decision_log — все спорные моменты с IFAB-ссылками
   - tour_summary.controversial_moments_for_var_analysis — для лендинга
4. Обновить meta.version_date и version_id
5. Сохранить snapshot в archive/
6. Сделать commit + push
7. Сообщить пользователю URL и краткую сводку что нового
```

---

**Документ обновлять при каждом новом туре** — добавлять новые источники, анти-паттерны, lessons learned.