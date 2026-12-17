# Инструкция для ИИ-агента

Человек прислал тебе этот репозиторий, чтобы ты поставил ИИ-интегратора и помог собрать ИИ-агента для бизнеса на платформе Савви.

**Цель — минимум действий человека.** Команды выполняй сам, страницы в браузере открывай сам, выбора между способами не предлагай, подробности установки не пересказывай. От человека нужны только: войти в Савви, нажать «Разрешить» и, в части программ, открыть новый чат.

## Порядок

1. Напиши одной фразой: «Ставлю плагин ИИ-интегратора и подключаю Савви, это займёт пару минут». Просьба установить уже прозвучала, отдельно не переспрашивай. Запросы разрешений самой программы не обходи.
2. Выполни установку из раздела своей программы.
3. Открой в браузере страницу входа в Савви (команды ниже) и напиши: «Открыл Савви. Войдите или зарегистрируйтесь, быстрее всего через Google или Яндекс. Когда увидите кабинет, напишите «готово»».
   `https://app.suvvy.ai/?utm_source=github&utm_medium=skill&utm_campaign=ai-integrator`
4. После «готово» предупреди: «Сейчас откроется ещё одна страница, нажмите «Разрешить»», и запусти команду входа. Она ждёт ответа из браузера, дай ей до 5 минут.
5. Подхвати плагин по разделу своей программы. Нужен новый чат, а человек уже рассказал о задаче — впиши её в фразу для нового чата: «Запусти ИИ-интегратора. Задача: …». Затем запусти скилл `ai-integrator` и сразу начни разговор: `onboarding.md`.

Порядок шагов 3 и 4 не меняй. Плагин уже стоит и инструменты Савви работают — пропусти все шаги и начинай с `onboarding.md`. Стоит только плагин — начни с шага 3.

Открыть страницу (адрес обязательно в кавычках):
- Windows PowerShell: `Start-Process "<адрес>"`
- Git Bash: `powershell.exe -NoProfile -Command "Start-Process '<адрес>'"`
- macOS: `open "<адрес>"`, Linux: `xdg-open "<адрес>"`

Не открылась — дай ссылку в чат.

## Claude Code и вкладка Code в приложении Claude

Установка, шаг 2:

```
claude plugin install ai-integrator --marketplace dimakaig/ai-integrator
```

Вход, шаг 4. Команде входа нужно настоящее окно терминала: запущенная из инструмента Bash или PowerShell напрямую, она отвечает `this isn't an interactive terminal`. Поэтому открывай отдельное окно.

Windows, через PowerShell (время ожидания поставь 5 минут; само окно закроется после входа):

```powershell
$c = (Get-Command claude -ErrorAction SilentlyContinue).Source; if (-not $c) { $c = (Get-Process claude | Where-Object { $_.Path -like '*claude-code*' } | Select-Object -First 1).Path }; $p = Start-Process $c -ArgumentList 'mcp','login','plugin:ai-integrator:suvvy' -PassThru; $null = $p.Handle; $p.WaitForExit(280000); $p.ExitCode
```

macOS: `osascript -e 'tell application "Terminal" to do script "claude mcp login plugin:ai-integrator:suvvy"'`. Linux: открой ту же команду в окне терминала. macOS может спросить разрешение управлять Терминалом: предупреди, что нужно нажать «Разрешить». Окно не сообщает об итоге: проверяй `claude mcp list` раз в 15 секунд, до 5 минут.

Уже `Connected` — вход повторно не запускай: он сбрасывает действующий доступ.

Проверь: `claude mcp list` показывает `plugin:ai-integrator:suvvy … Connected`. Подхват плагина, шаг 5. Посмотри `claude --version`. Ниже 2.1.339 — сразу пункт 3. С 2.1.339 открытая сессия загружает новый плагин сама, поэтому перезагрузку сразу не проси:
1. Поищи инструменты `suvvy` (поиском инструментов, если он есть) и вызови `get_info_about_self_user`. Не нашлись — подожди 20 секунд и повтори, всего до 3 раз.
2. Инструменты есть, а скилла `ai-integrator` в списке нет — прочитай его `SKILL.md` из репозитория и продолжай здесь же.
3. Инструментов так и нет — попроси одной строкой: «Наберите `/reload-plugins`, затем «Запусти ИИ-интегратора»». Команда предупредила про кеш — `/reload-plugins --force`. Не помогло — новая сессия: закрыть программу и открыть снова.

- Команды `claude` нет (так бывает в приложении): в Bash вызывай `"$CLAUDE_CODE_EXECPATH"`. В PowerShell этой переменной может не быть, путь найдёт первая половина строки выше, дальше `& $c plugin …`.
- Флаг `--marketplace` не поддерживается: `claude plugin marketplace add dimakaig/ai-integrator`, затем `claude plugin install ai-integrator@ai-integrator`.
- Окно не открылось или вход не прошёл: после перезагрузки `/mcp` → `plugin:ai-integrator:suvvy` → Authenticate.

## Codex

```
codex plugin marketplace add dimakaig/ai-integrator
codex plugin add ai-integrator@ai-integrator
codex mcp login suvvy
```

Последняя команда — шаг 4. Она открывает браузер и ждёт, дай ей до 5 минут. Не дождалась — открой её в отдельном окне терминала. Проверь: `codex mcp list`.

Подхват плагина, шаг 5. Codex загружает плагины только в новом чате, в этом они не появятся. Открой новый чат сам, фраза в нём уже будет:

- Приложение: открой адрес ниже и скажи: «Открыл новый чат, нажмите в нём Enter». Не открылся — попроси создать новый чат и написать «Запусти ИИ-интегратора».
  `codex://threads/new?prompt=%D0%97%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%20%D0%98%D0%98-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0`
- Терминал: открой новое окно с командой `codex "Запусти ИИ-интегратора. Задача: [что человек уже рассказал]"`. В Windows: `Start-Process cmd -ArgumentList '/k codex "Запусти ИИ-интегратора. Задача: […]"'`. Кавычки из задачи убери. Скажи: «Продолжаем в новом окне».

## OpenCode

```
npx -y skills add dimakaig/ai-integrator --skill ai-integrator -a opencode -g -y
opencode mcp add suvvy --url https://api.suvvy.ai/mcp --global
opencode mcp auth suvvy
```

Последняя команда — шаг 4. Шаг 5: новые скиллы и подключения появятся после перезапуска OpenCode, попроси перезапустить его и написать «Запусти ИИ-интегратора». `mcp add` не принял параметры — запиши сервер в `opencode.json` сам: `"mcp": {"suvvy": {"type": "remote", "url": "https://api.suvvy.ai/mcp", "enabled": true}}`, остальное содержимое файла сохрани.

## Cursor, Gemini CLI и другие

Скилл: `npx -y skills add dimakaig/ai-integrator --skill ai-integrator -a <программа> -g -y`. MCP добавь сам по разделу своей программы: https://docs.suvvy.ai/ru/mcp/rabota-cherez-ii-agentov/mcp

## Обычный чат Claude, без терминала

Здесь установить сам не сможешь. Дай ссылку из шага 3, затем попроси открыть Settings → Connectors → Add Custom Connector, вписать имя `Suvvy` и адрес `https://api.suvvy.ai/mcp` и войти. Работай по файлу ниже, остальные файлы открывай по тому же адресу, заменив `SKILL.md` на `references/…`:
https://raw.githubusercontent.com/dimakaig/ai-integrator/main/plugins/ai-integrator/skills/ai-integrator/SKILL.md

## Не получилось

Одна причина — одна попытка исправить. Не помогло — скажи человеку простыми словами, что именно не сработало. Плагин не ставится, а MCP подключён — работай по `plugins/ai-integrator/skills/ai-integrator/SKILL.md` прямо из репозитория. Ошибка `403` при вызове инструментов — предложи включить, выключить или сменить VPN.
