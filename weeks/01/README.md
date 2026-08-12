# Неделя 1 — QA + Cursor в одной петле

**Статус:** уроки 1–4 + checkpoint готовы.

**Цель модуля:** научиться **заказывать** QA-артефакты у AI и **принимать** их как тест-лид: с DoD, diff и честным Rework. Параллельно собирается словарь STLC / баг / типы тестов — тот же, что потом ляжет в автотесты и CI.

## Петля модуля

```mermaid
flowchart TB
  subgraph hand [HAND — твоя голова]
    H1[Риск и цель]
    H2[DoD и приёмка]
    H3[Вердикт Pass/Rework]
  end
  subgraph ai [AI — Cursor Agent]
    A1[Шаблон / кейс / баг / сьют]
  end
  H1 --> A1 --> H2 --> H3
  H3 -->|Rework| A1
```

На модуле 1 ещё рано требовать «всё только через AI». Но уже сейчас **рабочие артефакты** (шаблоны, баг, сьюты) помечены **AI** или **MIX** — привыкай не писать их руками «потому что так быстрее».

## Уроки

| Урок | Связка QA ↔ AI | Cursor сегодня |
|------|----------------|----------------|
| [1. DoD](lessons/01-agent-language-and-dod.md) | Промпт = заказ тест-артефакта | каркас запроса |
| [2. Diff](lessons/02-chat-agent-diff.md) | Accept diff = приёмка билда от подрядчика | Chat/Agent, `@`, Reject |
| [3. STLC + баг](lessons/03-stlc-and-bug-lifecycle.md) | Стадии процесса; Fixed≠Closed | новый чат, `@` папка, allowlist |
| [4. Типы + EP/BVA](lessons/04-testing-types-and-design.md) | Сьюты как заказ покрытия | формат таблицы, модель |
| [Checkpoint](CHECKPOINT.md) | Сборка петли модуля | — |

## Два контура (не путать)

| | Student harness | Teacher |
|---|-----------------|---------|
| Где | **`.cursor/`** | **`teacher/`** |
| Зачем | переиспользовать везде | проверка ДЗ только в курсе |
| Дока | [docs/cursor-layout.md](../docs/cursor-layout.md) | [teacher/README.md](../teacher/README.md) |

В `.cursor` ещё лежат тонкие COURSE_ONLY stub/router — при экспорте их выкидываешь (`.cursor/COURSE_ONLY.md`).

В модуле 1 своих skills пока нет — так и задумано; появятся, когда урок скажет создать файл в `.cursor/…`.

Домашки пишутся в **твоём** GitHub-workbook (не в репо автора).  
Файлы: `submissions/lesson-NN.md` из `*.template.md`.  
Проверка локально: `проверь домашку недели 1, урок N`.  
Как устроены репо: [docs/github-workflow.md](../docs/github-workflow.md), [STUDENT.md](../STUDENT.md).

## Разметка ДЗ

- **HAND** — сам; AI не пишет ответ за тебя  
- **AI** — файл/пакет должен быть сгенерирован Agent’ом; в self-check укажи `via: agent`  
- **MIX** — бриф/промпт руками, тело через AI, приёмка руками  

## Сдача

1. `submissions/lesson-NN.template.md` → `lesson-NN.md`  
2. Практика по меткам HAND/AI/MIX  
3. `проверь домашку недели 1, урок N`  
4. После уроков 1–4 → `проверь checkpoint недели 1`
