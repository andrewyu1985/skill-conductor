# skill-conductor

Скилл для Claude Code: полный жизненный цикл агентских скиллов — **создание → тестирование → ревью → улучшение → упаковка**.

Режимы: CREATE / IMPROVE / VALIDATE / REVIEW / OPTIMIZE / PACKAGE (подробности в [SKILL.md](SKILL.md)).

## Установка

### Глобально (для всех проектов)

```bash
git clone https://github.com/andrewyu1985/skill-conductor.git ~/.claude/skills/skill-conductor
```

### Только для одного проекта

```bash
git clone https://github.com/andrewyu1985/skill-conductor.git .claude/skills/skill-conductor
```

После клонирования перезапустить сессию Claude Code — скилл подхватится автоматически.

## Обновление

```bash
cd ~/.claude/skills/skill-conductor && git pull
```

## Использование

Просто попросить Claude: «создай скилл для X», «протестируй этот скилл», «почему скилл не триггерится» — skill-conductor включится сам.

## Состав

- `SKILL.md` — основные инструкции и режимы
- `scripts/` — Python-утилиты (evals, валидация, упаковка, оптимизация description)
- `agents/` — промпты субагентов (analyzer, comparator, grader)
- `references/` — паттерны и схемы
- `eval-viewer/` — HTML-просмотрщик результатов evals
