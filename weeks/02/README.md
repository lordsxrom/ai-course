# Неделя 2 — Web: Tip Calculator + unit + CI

**Приложение:** Tip Calculator (React + TS + Vite) — первое «живое» после бумажных кейсов модуля 1.

**Петля недели:** бриф из spec → AI собирает app → ты принимаешь → unit по `tip-suites` → CI как судья → первый rule в `.cursor/`.

| Урок | Тема | Статус |
|------|------|--------|
| 1 | [Scaffold + Git в workbook](lessons/01-scaffold-and-git.md) | **открыт** |
| 2 | Unit на логику + маппинг кейсов | скоро |
| 3 | GitHub Actions + rule web-testing | скоро |
| 4 | Smoke/regression + run-and-fix | скоро |

Spec: [`spec/tip-calculator.md`](spec/tip-calculator.md)

## Workbook

Ответы — в **своём** GitHub (template). Commit/push после каждого урока.

```bash
# в корне workbook
git add projects/web-tip-calculator weeks/02/submissions/lesson-01.md
git commit -m "week2 lesson1: tip calculator scaffold"
git push
```

Проверка: `проверь домашку недели 2, урок 1`

## Связь с модулем 1

| Модуль 1 | Неделя 2 |
|----------|----------|
| `tip-suites.md` | станет входом для unit (урок 2) |
| EP/BVA tip 0…30 | assert'ы в Vitest |
| Accept diff | приёмка scaffold Agent'ом |

## Два контура

- `.cursor/` — твой харнес (с 2.3 появится первый rule)  
- `teacher/` — только проверка  

[docs/cursor-layout.md](../../docs/cursor-layout.md) · [docs/github-workflow.md](../../docs/github-workflow.md)
