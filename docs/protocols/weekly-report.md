# Weekly self-report (воскресный отчёт)

Расширение `[MORNING_BRIEF]` для воскресений. Триггерится из CLAUDE.md: если `date +%u` = 7, после отправки обычного брифа выполни этот протокол и отправь weekly-report **отдельным сообщением**.

## Когда запускать

Внутри обработки `[MORNING_BRIEF]`, **после** того как обычный бриф отправлен. Условие:

```bash
[ "$(date +%u)" = "7" ] || exit 0
```

## Временной диапазон

Последние 7 полных календарных дней, **не включая сегодня**:

```bash
START=$(date -d '7 days ago' +%Y-%m-%d)   # включительно
END=$(date -d 'yesterday'  +%Y-%m-%d)     # включительно
```

Например, для воскресенья 2026-04-26: `START=2026-04-19`, `END=2026-04-25`.

## Метрики

Если какая-то метрика не посчиталась (нет файла, parse error) — пропусти её раздел, **не роняй отчёт**. Если упало всё — weekly-report не отправляй вовсе, основной MORNING_BRIEF уже ушёл.

### 1. Сообщения по типам

Источник: `/home/claude/.local/state/claude-telegram-bot/audit/audit.log`. Plain text, запись = блок с полями `timestamp:` (ISO) и `message_type:`.

```bash
awk -v start="$START" -v end="$END" '
  /^timestamp:/ { ts = substr($2, 1, 10); recent = (ts >= start && ts <= end) }
  recent && /^message_type:/ { counts[$2]++ }
  END { for (t in counts) print t, counts[t] }
' /home/claude/.local/state/claude-telegram-bot/audit/audit.log
```

Маппинг в отчёт:

| audit | в отчёте |
|-------|----------|
| TEXT | текст |
| VOICE | голос |
| PHOTO | фото |
| VIDEO | видео |
| DOCUMENT | документ |
| CALLBACK, TRIGGER | **не считать** — это кнопки и системные триггеры, не пользовательские сообщения |

Строка `Сообщений: N` — сумма отображённых типов. Типы с `count == 0` не показывай.

### 2. Заметки

```bash
notes=$(find ~/workspace/notes -maxdepth 1 -type f -name '*.md' -newermt "$START 00:00" ! -newermt "$END 23:59" 2>/dev/null | wc -l)
inbox=$(find ~/workspace/inbox -maxdepth 1 -type f -name '*.md' -newermt "$START 00:00" ! -newermt "$END 23:59" 2>/dev/null | wc -l)
```

Строка: `Заметки: (notes+inbox) сохранено (notes: A, inbox: B)`. Если `notes + inbox == 0` — раздел опускай.

### 3. Напоминания

Источник: `~/workspace/reminders/*.md`, frontmatter с `created_at`, `sent_at`, `status`.

```bash
REM=~/workspace/reminders

# Созданных за неделю (по created_at)
created=$(awk -v s="$START" -v e="$END" '
  FNR==1 { matched=0 }
  /^created_at:/ { d=substr($2,1,10); if (d>=s && d<=e) matched=1 }
  END { if (matched) print FILENAME }
' "$REM"/*.md 2>/dev/null | wc -l)

# Альтернативная надёжная версия через цикл
created=0; fired=0
for f in "$REM"/*.md; do
  [ -f "$f" ] || continue
  cd=$(awk '/^created_at:/ {print substr($2,1,10); exit}' "$f")
  sd=$(awk '/^sent_at:/    {print substr($2,1,10); exit}' "$f")
  [ -n "$cd" ] && [ "$cd" \> "$(date -d "$START -1 day" +%Y-%m-%d)" ] && [ "$cd" \< "$(date -d "$END +1 day" +%Y-%m-%d)" ] && created=$((created+1))
  [ -n "$sd" ] && [ "$sd" \> "$(date -d "$START -1 day" +%Y-%m-%d)" ] && [ "$sd" \< "$(date -d "$END +1 day" +%Y-%m-%d)" ] && fired=$((fired+1))
done

pending=$(grep -l "^status: pending" "$REM"/*.md 2>/dev/null | wc -l)
cancelled=$(find "$REM" -maxdepth 1 -name '*.md' -newermt "$START 00:00" ! -newermt "$END 23:59" 2>/dev/null \
  | xargs -r grep -l "^status: cancelled" 2>/dev/null | wc -l)
```

Строка: `Напоминания: C создано, F сработало, P висит, X отменено`.

- Если `C == 0 && F == 0 && cancelled == 0` — раздел опускай целиком (тишина).
- Если `pending == 0` — не упоминай «висит». То же для «отменено».
- «создано / сработало» — показывай обе (даже если одна равна 0), если хоть одна > 0.

### 4. Журнал

```bash
journal=$(find ~/workspace/journal -maxdepth 1 -type f -name '*.md' -newermt "$START 00:00" ! -newermt "$END 23:59" 2>/dev/null | wc -l)
```

Строка `Журнал: J записей` **только если `J > 0`**. Для первых недель использования journal пустой — это норма, не показываем.

### 5. Токены

Источник: `/home/claude/.local/state/claude-telegram-bot/token-budget/YYYY-MM-DD.json`.

```bash
cd /home/claude/.local/state/claude-telegram-bot/token-budget
total=0; maxval=0; maxday=""; active=0
for i in 1 2 3 4 5 6 7; do
  day=$(date -d "$i days ago" +%Y-%m-%d)
  [ -f "$day.json" ] || continue
  val=$(python3 -c "import json; print(json.load(open('$day.json'))['usage']['total_tokens'])" 2>/dev/null) || continue
  total=$((total + val))
  active=$((active + 1))
  if [ "$val" -gt "$maxval" ]; then maxval=$val; maxday=$day; fi
done
```

Если `active == 0` — раздел опускай.

Вычисления (bash `$(())` целочисленное, для ratio — python/awk):
- `avg = total / active`
- `ratio = maxval / avg` (одна цифра после запятой)

Формат раздела:

```
Токены: {total_compact} за неделю[ (по {active} активных дней из 7)]
  средне: {avg_compact}/день
  пик: {DD mmm.} — {max_compact} (×{ratio})
```

Правила:
- Пометка `(по N активных дней из 7)` — **только если `active < 4`**. Для `active ∈ [4..7]` — без пометки.
- Строка «пик» — **только если `maxval / avg >= 1.2`**. Иначе пик неинформативен, показывай только «средне/день».
- Компактное форматирование чисел (M/K):
  - `>= 1_000_000` → `N.NM` с двумя знаками, потом `.replace(/\.?0+$/, '')` (чтоб «2.00M» → «2M», «1.20M» → «1.2M», «1.23M» остаётся).
  - `>= 1_000` → `N.NK` с одним знаком, trailing `.0` убирать.

## Форматирование дат

Сокращения русских месяцев (три буквы + точка, кроме «май»):

| # | abbr | | # | abbr |
|---|------|---|---|------|
| 1 | янв. | | 7 | июл. |
| 2 | фев. | | 8 | авг. |
| 3 | мар. | | 9 | сен. |
| 4 | апр. | | 10 | окт. |
| 5 | май | | 11 | ноя. |
| 6 | июн. | | 12 | дек. |

**Заголовок:** `📊 Неделя (DD–DD mmm. YYYY)` — если диапазон в одном месяце.
`📊 Неделя (DD mmm. – DD mmm. YYYY)` — на стыке месяцев (с пробелами вокруг тире).

**Дата в теле** (пик-день): `22 апр.` (без года).

## Итоговый формат сообщения

Реальное сообщение строится из блоков, которые удалось посчитать. Пример полного:

```
📊 Неделя (19–25 апр. 2026)

Сообщений: 47
  • текст: 28
  • голос: 15
  • фото: 3
  • документ: 1

Заметки: 12 сохранено (notes: 3, inbox: 9)
Напоминания: 7 создано, 5 сработало, 1 висит

Токены: 8.5M за неделю
  средне: 1.2M/день
  пик: 22 апр. — 2.1M (×1.7)
```

Разделы отделяй **одной пустой строкой**. Не вставляй пустых строк после заголовка типов сообщений.

## Отправка

Обычный plain text (не Markdown, не HTML — проще для отладки). Отправлять через тот же канал что и MORNING_BRIEF — в клиенте придёт вторым push-уведомлением.

## Fail-safe

- Если какой-то блок упал (нет файла, parse error) — пропусти его, продолжи остальные.
- Если удалось посчитать **ноль метрик** — weekly-report **не отправляй**, чтобы не засорять чат пустышкой.
- Ошибки в отладочный канал не шли — основной бриф уже доставлен, weekly-report опциональный.
