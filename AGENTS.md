# Paperbound: правила для кода

Этот файл читают все ИИ-агенты (Claude Code, Codex, Cursor, Gemini и др.). Общий контекст проекта (роль, правила Макса, память, статус) лежит в хабе BAD DUCK: `projects/paperbound/` (AGENTS.md, SETTINGS.md, memory/). Отвечай Максу по-русски.

## Проект
- Unity **6000.2.0f1**, URP 17.2, Input System, Localization, TextMesh Pro, FMOD, DOTween. Цель — ПК/Steam.
- Открывать проект только в 6000.2.0f1. Мобильные и веб-сборки отложены, их код не трогать и не развивать.

## Ветки
- Рабочая ветка `dev`. Работа идёт в своей ветке → PR в `dev`.
- В `master` — только на вехах и только с согласия Макса.
- PR с игровым кодом, который не компилировался в Unity, оставлять черновиком.
- Историю не переписывать, чужие ветки не трогать (репозиторий eon704, есть соавтор).

## Где что
- `Assets/Scripts/Core` — единое ядро правил (asmdef `Paperbound.Core`, без UnityEngine). Все правила хода, решатель и метрики живут только здесь; игра, редактор уровней и подсказки вызывают `Rules.Apply`. Не дублировать правила в MonoBehaviour.
- `Assets/Scripts` — игра (Board, Player, BoardPiece, UI, Save, Biome/*View).
- `Assets/Editor` — редакторские инструменты (LevelEditorWindow, PblLevelImporter).
- `Tools/` — .NET-проекты вне Unity: тесты ядра, LevelReport, LevelSearch, уровни `.pbl` по мирам в `Tools/Levels/<мир>/` со сводками. Подробности — `Tools/README.md`.

## Проверки
```bash
dotnet test Tools/Paperbound.Core.Tests            # .NET 8; в облаке: apt-get install -y dotnet-sdk-8.0
dotnet run --project Tools/LevelReport -- check Tools/Levels/forest/forest-01.pbl
```
Новая механика = код в Core + тесты + проверка уровней решателем. Изменения игрового кода проверяются компиляцией в Unity на ПК Макса.

## Нельзя
- Трогать `Assets/_ThirdParty` и `Assets/Plugins`.
- Править текстом вслепую `.unity`, `.prefab`, `.asset` — только в редакторе Unity или через редакторский скрипт.
- Коммитить секреты, папки `Library/`, `Builds/`, `Logs/`, `UserSettings/`.
- Расширять возможности форм сверх плана геймдизайна без решения Макса/штаба.
