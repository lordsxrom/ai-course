# COURSE_ONLY — не тащить в другие проекты

Файлы ниже нужны, пока воркспейс = репо `ai-course`.  
При копировании харнеса в Tip Calculator / работу / Bug Tracker — **исключи**:

| Путь | Зачем был |
|------|-----------|
| `.cursor/rules/course-workspace.mdc` | Раскладка курса + роутинг проверки ДЗ |
| `.cursor/skills/grade-homework/` | Stub → `teacher/skills/grade-homework` |
| `.cursor/COURSE_ONLY.md` | Этот список |
| `.cursor/README.md` | Можно заменить своим README проекта |

Папка **`teacher/`** целиком — только курс, никогда не export.

Всё остальное, что ты добавишь в `.cursor/rules` и `.cursor/skills` по урокам — как раз portable student harness.
