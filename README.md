<p align="center">
  <a href="https://jmvcc.dev"><img src="logo.svg" alt="JMVCC" width="360"></a>
</p>

<p align="center">
  <b>Мини-игры для JustMC — текстом, а не блоками.</b><br>
  Пишешь <code>.jc</code>, получаешь модуль, который грузит сервер меньше, чем ручная сборка.
</p>

<p align="center">
  <a href="https://jmvcc.dev"><b>Сайт</b></a> ·
  <a href="https://jmvcc.dev/guide/start">Начать</a> ·
  <a href="https://jmvcc.dev/guide/mcp">Подключить к агенту</a> ·
  <a href="https://jmvcc.dev/llms.txt">llms.txt</a> ·
  <a href="https://jmvcc.dev/guide/jmcc-vs-jmvcc">jmcc vs JMVCC</a> ·
  <a href="https://discord.gg/5PUtkAXrxk">Discord</a>
</p>

```jc
save var %player%_coins

event<player_break_block> {
  if (variable::random_in_range(1, 100) <= 25) {
    player::give_items(item("diamond"), 1)
    %player%_coins += 5
  }
}
```

## Что умеет

- **Дешёвый код.** С `-O` тестовые игры грузят сервер на 10% меньше. `x == 6` стоит серверу в 4,5 раза меньше, чем у jmcc.
- **Ровно по пределу сервера.** Строка режется на 67 блоках, а не на 43, — меньше строк мира и лишних вызовов.
- **Ошибки до заливки.** 63 из 70 типичных ошибок ИИ получают готовую строку-исправление. Тихие ловушки сервера (игрок без цели, `forever` без `wait`, деление на 0) — предупреждения.
- **В игру одной командой.** Мод-мост JMVCC Bridge: `jmvcc client deploy` заливает код и сразу показывает ошибки сервера.
- **Для ИИ-агентов.** MCP-сервер `jmvcc mcp` (Claude Code, Cursor, VS Code, Codex), `llms.txt` и скилл: агент пишет `.jc` с первого раза.
- **Декомпилятор.** Модуль из игры → `.jc` → тот же модуль: 98,6% модулей игроков проходят круг без потерь.
- **Язык как у людей.** `for`, `while`, тернарник, `??`, словари, константы, время `5s`, свои параметры функций и рекурсия.

## Статус

Исходники пока закрыты: тут лежат README и сайт ([jmvcc.dev](https://jmvcc.dev), ветка `gh-pages`).
Сборку можно получить у автора.

## Баги и идеи

Пиши в [Discord](https://discord.gg/5PUtkAXrxk): баги, идеи, помощь, свои игры.

## Авторы

[hillmorp](https://github.com/hillmorp) и модели Claude — [кто что делал](https://jmvcc.dev/guide/authors).
Основа — [jmcc](https://github.com/justmc-os/jmcc) от rqbik и контрибьюторов. MIT.
