# Frontmatter Formats

Этот документ — форматы frontmatter для всех типов markdown-файлов в workspace.
Сюда нужно заходить при создании или редактировании заметок/inbox/journal/reminders.
Смотри также: CLAUDE.md (что куда сохранять), docs/protocols/reminder-trigger.md (жизненный цикл reminder frontmatter).

---

## Заметки, inbox, журнал

Все markdown-файлы в `notes/`, `inbox/`, `journal/` начинаются с frontmatter:

```
---
date: 2026-04-24 14:30:00
source: telegram | voice | photo | manual
tags: [tag1, tag2]
---
```

Поля:
- `date` — `YYYY-MM-DD HH:MM:SS`, текущее время создания.
- `source` — `telegram` (обычный текст), `voice` (из голосового), `photo` (из фото-сообщения), `manual` (ручное добавление вне бота).
- `tags` — 3-4 тега на языке оригинала, свободные, релевантные содержанию.

Для голосовых сообщений добавляй `source: voice` и поле `raw_transcription: <текст>` если делал правки для читаемости.

## Напоминания

Файлы в `~/workspace/reminders/<timestamp>-<slug>.md`:

```
---
remind_at: YYYY-MM-DD HH:MM:SS
created_at: YYYY-MM-DD HH:MM:SS
status: pending
recurrence: none
context: <короткая фраза для восстановления контекста, 1-2 предложения из диалога>
---
<содержание напоминания в свободной форме>
```

Поля:
- `remind_at` — время, когда scheduler должен триггернуть.
- `created_at` — время создания файла.
- `status` — `pending` (в очереди), `sent` (отправлено), `cancelled` (отменено).
- `recurrence` — `none` (одноразовое, по умолчанию), `daily` (ежедневное), `weekly` (еженедельное).
- `context` — заметка для восстановления, почему это напоминание важно.

После отправки (см. `docs/protocols/reminder-trigger.md`) добавляется поле:
- `sent_at` — **фактическое время отправки** (текущее время в момент шага 5 протокола), **не равно** `remind_at`.

## Имена файлов

- Заметки / inbox / journal: `YYYY-MM-DD_HH-MM-SS_<slug>.md` (slug — 3-5 слов из содержания, транслит или английский, через дефис, нижний регистр).
- Reminders: `YYYY-MM-DD_HH-MM-SS_<slug>.md` (timestamp в имени — это `remind_at`, не `created_at`).
