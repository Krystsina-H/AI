# Подключение skills к Codex

Skills находятся в каталоге обнаружения проекта:

- `.agents/skills/pr/SKILL.md`
- `.agents/skills/task-check/SKILL.md`

Для каждого сохранён `agents/openai.yaml` с `policy.allow_implicit_invocation: false`: запуск только по явному запросу. Требуемое заданием поле `disable-model-invocation: true` также сохранено.

Предыдущие отчёты описывают реальные ручные запуски до переноса и поэтому содержат исторические пути `.codex/skills`. Их результаты не являются подтверждением нативного вызова через меню приложения.

В поле сообщения Codex выберите `pr` из меню `/` или через `$pr`. Для второго skill передайте `overdue` или `storage`. Если новые skills не появились, перезапустите Codex и откройте этот проект.

Подстановки команд имеют предусмотренный в skill запасной вариант: агент явно выполняет команды. Автоматическая обработка синтаксиса из задания отдельно не проверена.

Документация: https://learn.chatgpt.com/docs/build-skills и https://learn.chatgpt.com/docs/reference/slash-commands.
