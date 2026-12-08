# qai07-grigorev-multiagent-system

Мультиагентная система для курса по агентному тестированию.

Агент читает требования в Confluence, ревьюит их, проектирует задачи в Jira и тестовую модель в TestRail. Инструкция агента — [AGENTS.md](AGENTS.md).

Skills:

- [requirement-review](skills/requirement-review/SKILL.md) — противоречия, неоднозначности, пробелы и готовность требований;
- [task-design](skills/task-design/SKILL.md) — задачи Jira;
- [test-design](skills/test-design/SKILL.md) — позитивные, негативные и граничные кейсы TestRail.

`task-design` и `test-design` запускаются параллельно после quality gate ревью. Результаты прогона пишутся в `artifacts/<pageId>/`.

Проект Jira и проект TestRail передаются на вход. Учётные данные TestRail лежат в `.env` и в git не входят.
