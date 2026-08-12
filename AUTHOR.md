# Автор курса — публикация

Ты ведёшь **curriculum**-репо. Ответы студентов в него не попадают.

1. Прочитай [`docs/github-workflow.md`](docs/github-workflow.md).  
2. Перед push на GitHub: `git status` — нет ли `lesson-*.md` / practice / projects с чужой работой.  
3. Включи template: `gh repo edit --template` (или Settings → Template repository).  
4. Студентам отдаёшь ссылку + [`STUDENT.md`](STUDENT.md).

Локально ты можешь сам проходить курс как студент: либо отдельный clone workbook, либо держать ответы untracked (их ест `.gitignore`). Для чистого автора удобнее второй clone из template под другим именем папки.
