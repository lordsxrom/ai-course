# Cursor Harness Course — QA → Automation

Личный курс: ты остаёшься QA-мозгом, а Cursor становится фабрикой рабочих артефактов (кейсы, баги, тесты, CI) под твоим приёмным контролем.

## Одна петля на весь курс

```mermaid
flowchart LR
  QA[QA: что проверить / риск / DoD] --> AI[Cursor: сгенерировать артефакт]
  AI --> AQA[AQA: прогон / CI / автотест]
  AQA --> QA
```

- **QA** — постановка, дизайн, приоритет, приёмка, баг как факт.  
- **AI + Cursor** — черновик и правка артефактов по твоему DoD.  
- **AQA** — то, что можно гонять повторно (скрипты, CI, отчёты).

## Руками vs через AI

| Метка | Значит |
|-------|--------|
| **HAND** | Сам. AI можно спросить «объясни», нельзя писать ответ/артефакт за тебя. |
| **AI** | Артефакт через Agent; ты принимаешь по DoD/diff. |
| **MIX** | Бриф/промпт руками; тело AI; приёмка руками. |

К концу курса почти всё тело артефактов — через AI; ты оркестрируешь и принимаешь.

## GitHub: задания и ответы раздельно

| Репо | Кто | Содержимое |
|------|-----|------------|
| **Curriculum** (твой GitHub, template) | Автор | уроки, rubrics, templates, `teacher/` |
| **Workbook** (GitHub студента) | Студент | то же + сдачи, practice, `projects/`, свой `.cursor` |

Дока: [`docs/github-workflow.md`](docs/github-workflow.md) · студенту: [`STUDENT.md`](STUDENT.md) · автору: [`AUTHOR.md`](AUTHOR.md)

## Student `.cursor/` vs Teacher

| Контур | Путь | Portable |
|--------|------|----------|
| **Твой харнес** | `.cursor/` | Да (минус COURSE_ONLY) |
| **Препод** | `teacher/` | Нет |

Подробно: [`docs/cursor-layout.md`](docs/cursor-layout.md).

## Формат

- **8 недель**, плотный темп  
- Teacher проверяет: `проверь домашку недели N, урок M`  
- Приложения учебные; ценность — процесс и харнес  

## Стек

| Платформа | Стек | Приложение |
|-----------|------|------------|
| Web | TS + React | Tip Calculator |
| Android | Kotlin + Compose | Water Tracker |
| iOS | Swift + SwiftUI | Countdown List |
| Black-box | Playwright | Yango Motors |
| Позже | Appium (Kotlin) | один сценарий |
| Выпускной | — | Bug Tracker |

## Недели

| # | Тема | Статус |
|---|------|--------|
| 01 | [Cursor + основы QA](weeks/01) | **готов** |
| 02 | [Web: Tip Calculator + unit + CI](weeks/02) | **урок 1 открыт** |
| 03–08 | mobile, harness, Yango, выпускной | скоро |

**Сейчас:** [Неделя 2 → Урок 1](weeks/02/lessons/01-scaffold-and-git.md)

## Точки входа Teacher

| | |
|---|---|
| Логика | `teacher/rules/teacher.mdc`, `teacher/skills/grade-homework/` |
| Stub в Cursor | `.cursor/skills/grade-homework/` (COURSE_ONLY) |
| Workspace rule | `.cursor/rules/course-workspace.mdc` (COURSE_ONLY) |
