# COURSE_ONLY — не тащить в другие проекты

Файлы ниже нужны, пока воркспейс = репо `ai-course`.  
При копировании **portable** харнеса в другой проект — **исключи**:

| Путь | Зачем |
|------|--------|
| `.cursor/rules/course-workspace.mdc` | Раскладка + роутинг |
| `.cursor/skills/grade-homework/` | Проверка ДЗ → `teacher/` |
| `.cursor/skills/scaffold-*/` | Болванки приложений → `teacher/skills/scaffold-*/` |
| `.cursor/COURSE_ONLY.md` | Этот список |
| `.cursor/README.md` | Заменить README проекта |

Папка **`teacher/`** целиком — только курс, never export.

**Scaffold skills** в workbook студента работают, пока есть `teacher/` + stubs. В чистый portable `.cursor/` (без teacher) scaffold не копируются — студент к тому моменту собирает свой `write-scaffold` или копирует ТЗ в промпт.

Всё остальное в `.cursor/rules` и `.cursor/skills` (не из таблицы) — твой portable harness.
