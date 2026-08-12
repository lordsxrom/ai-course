# Где что лежит: `.cursor` vs `teacher`

```mermaid
flowchart TB
  subgraph portable [Переиспользуешь где угодно]
    C[".cursor/ — STUDENT harness"]
  end
  subgraph course_only [Только репо ai-course]
    T["teacher/ — преподаватель"]
    W["weeks/ templates/ docs уроков"]
    Stub[".cursor stub COURSE_ONLY"]
  end
  Stub -->|роутит проверку ДЗ| T
  C -->|копируешь в| P[другие проекты / projects/*]
```

## Student = корневой `.cursor/`

Cursor и так ищет rules/skills здесь. Значит твой харнес:

1. Растёт в `.cursor/` по мере курса  
2. Подхватывается в этом воркспейсе  
3. Копируется в другие репо **почти целиком**

См. [`.cursor/README.md`](../.cursor/README.md).

Когда урок скажет «создай skill/rule» — путь по умолчанию:

- `.cursor/skills/<name>/SKILL.md`
- `.cursor/rules/<name>.mdc`

## Teacher = `teacher/` (особый контур)

| | |
|---|---|
| Роль | `teacher/rules/teacher.mdc` |
| Проверка | `teacher/skills/grade-homework/SKILL.md` |
| Зачем отдельно | Не засорять portable-харнес преподом |

Чтобы Cursor в курсе всё же находил команду «проверь домашку», в `.cursor` лежат **тонкие COURSE_ONLY** файлы:

- `.cursor/skills/grade-homework/SKILL.md` — stub → читает `teacher/…`
- `.cursor/rules/course-workspace.mdc` — раскладка + роутинг

Их **нельзя** тащить в другие проекты: список [`.cursor/COURSE_ONLY.md`](../.cursor/COURSE_ONLY.md).

## Экспорт — чеклист

| Копировать | Не копировать |
|------------|----------------|
| Свои `.cursor/rules/*.mdc` | `course-workspace.mdc` |
| Свои `.cursor/skills/*` | stub `grade-homework` |
| | вся папка `teacher/` |
| | `weeks/`, submissions, rubrics |

## `harness/` папка

Устарела как место хранения. См. [`harness/README.md`](../harness/README.md) — редирект на `.cursor/`.

## Связь с ДЗ

| Метка | Куда писать артефакт харнеса |
|-------|------------------------------|
| Новый ученический skill/rule | `.cursor/…` |
| Правка логики проверки ДЗ | `teacher/…` (обычно не твоя задача) |
| Кейсы, баги, сдачи | `weeks/`, `templates/`, `docs/` |
