# Модуль 2 — Web: Tip Calculator

**Приложение:** калькулятор чаевых (React + TypeScript + Vite)  
**Зачем:** первый «живой» продукт после бумажных кейсов; дальше — unit-тесты и CI.

Код живёт в `projects/web-tip-calculator/` **в твоём workbook**, не в репозитории автора.

---

## Программа модуля

| # | Тема | Статус |
|---|------|--------|
| 1 | Scaffold приложения + Git | ✅ [открыт](lessons/01-scaffold-and-git.md) |
| 2 | Unit-тесты (Vitest) по `tip-suites` | скоро |
| 3 | GitHub Actions + rule в `student/rules/` | скоро |
| 4 | Smoke / regression, run-and-fix | скоро |

**Spec:** [spec/tip-calculator.md](spec/tip-calculator.md)

---

## Урок 1 — что сделаешь

1. Вызовешь skill **`scaffold-web-tip-calculator`** (или промпт из урока)  
2. Agent соберёт проект в `projects/web-tip-calculator/`  
3. Проверишь smoke: bill=100, tip=10, split=1 → total=110  
4. Закоммитишь и запушишь в **свой** GitHub  
5. Сдашь: `проверь домашку недели 2, урок 1`

Быстрый вызов skill:

```text
Используй skill scaffold-web-tip-calculator.
Фаза: scaffold.
Создай projects/web-tip-calculator/
```

Полное ТЗ: [teacher/skills/scaffold-web-tip-calculator/SKILL.md](../../teacher/skills/scaffold-web-tip-calculator/SKILL.md)

---

## Git после урока

```bash
git add projects/web-tip-calculator weeks/02/submissions/lesson-01.md
git commit -m "week2 lesson1: tip calculator scaffold"
git push
```

---

## Связь с модулем 1

| Из модуля 1 | В модуле 2 |
|-------------|------------|
| `weeks/01/practice/tip-suites.md` | основа для unit (урок 2) |
| EP/BVA tip 0…30 | assert'ы в Vitest |
| Accept / Reject diff | приёмка scaffold |

Если `tip-suites` ещё нет — пройди [урок 1.4](../01/lessons/04-testing-types-and-design.md) или сгенерируй сuites по spec.

---

## Начать

→ [Урок 2.1 — Scaffold и Git](lessons/01-scaffold-and-git.md)

Не создан workbook? → [STUDENT.md](../../STUDENT.md)
