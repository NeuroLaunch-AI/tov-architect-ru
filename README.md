# Стиль речи

Снимет твою манеру с твоих же текстов, чтобы нейронка писала твоим голосом.

Skill для ИИ-агентов и инструкция для обычного чата. Один из бесплатных бонусов к подаркам на [neurolaunch.ru/gifts](https://neurolaunch.ru/gifts/?g=8&utm_source=github&utm_medium=readme&utm_campaign=gifts).

## Что делает

- Разбирает 3-5 твоих текстов или расшифровки голосовых
- Все примеры берёт из твоих цитат
- Собирает паспорт стиля с образцами и блоком для вставки в любой чат
- Проверяет себя на пробном тексте и правит по твоему ответу

## Поставить за 2 минуты, без кода

1. Скачай [tov-architect-ru.zip](https://github.com/NeuroLaunch-AI/tov-architect-ru/releases/latest/download/tov-architect-ru.zip). Архив не распаковывай.
2. В Claude открой **Settings -> Capabilities** и включи **Code execution and file creation** (в новом меню **Create and edit files**).
3. Открой **[Plugins](https://claude.ai/plugins)**, нажми **Add -> Upload plugin** и выбери ZIP. Если в меню вместо Plugins стоит Customize: **Customize -> Skills -> + -> Create skill -> Upload a skill**. [Справка Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. В новом чате напиши: "Собери мой стиль речи по этим текстам: [вставь тексты]".

Нет Claude? Возьми короткий промпт [на странице подарков](https://neurolaunch.ru/gifts/?g=8&utm_source=github&utm_medium=readme&utm_campaign=gifts) или скопируй `SKILL.md` без блока между `---` в инструкции проекта ChatGPT.

## Claude Code и другие агенты

```bash
git clone https://github.com/NeuroLaunch-AI/tov-architect-ru.git ~/.claude/skills/tov-architect-ru
```

## Кто сделал

Иван Суранов, [NeuroLaunch_AI](https://t.me/NeuroLaunch_AI). Устал вставлять инструкции в каждый чат, посмотри [Таппи](https://neurolaunch.ru/agent/): личный ИИ-агент в Telegram на твоём сервере, который помнит твой продукт, клиентов и стиль.

Лицензия MIT.
