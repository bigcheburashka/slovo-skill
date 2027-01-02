# Slovo · скилл для расшифровки аудио и видео

[Slovo](https://slovoai.me/) распознаёт речь в браузере на вашем устройстве. Агент может запустить расшифровку, следить за прогрессом или подготовить конспект с таймкодами. Для управления сайтом агенту нужен доступ к **локальному браузеру** с выбором файла. Расширение и ключ API не требуются.

Чтобы проверить цитату, нажмите на таймкод в Slovo и прослушайте фрагмент. Запись с микрофона можно скачать в WAV или MP3. Для конспекта достаточно текста с таймкодами.

[Инструкция для агента](https://slovoai.me/llms.txt) · [SKILL.md](skills/slovo/SKILL.md) · [Установка / Install](#install) · [English](#english)

Для Slovo и будущей английской версии `Speech2.me` нужен один скилл `slovo`. Если расшифровка уже открыта, оставьте её в той же вкладке.

## Как работать без интернета

Скилл — это инструкция для агента. Распознавание выполняет Slovo в браузере на вашем устройстве. Скилл не устанавливает модели и не ограничивает сетевой доступ агента.

1. Пока есть интернет, установите скилл и откройте Slovo. Выберите язык записи и режим обработки. Нажмите **Настройки → Как это работает → Скачать заранее**.
2. Отключите сеть, откройте Slovo в том же профиле браузера и проверьте короткую запись. Если модель отсутствует, вернитесь к загрузке до начала работы.
3. Для полностью локальной работы нужен агент с локальной моделью и управлением браузером без сети. Дайте ему установленную инструкцию и укажите нужную вкладку. Если агент требует облачного подключения, можно расшифровать запись самостоятельно в Slovo.

Не отправляйте запись в удалённый браузер. Если делитесь экспортом в чате, его содержимое становится доступно сервису чата.

## Попробовать без установки

Скопируйте один запрос в чат агента. В Slovo такие же команды есть в настройках, в разделе «ИИ-агенты».

**Без деталей** — режим по умолчанию.

> Прочитай https://slovoai.me/llms.txt и расшифруй в Slovo запись, которую я выберу. Сообщи только прогресс и готовность. Не читай и не выгружай текст. Оставь результат открытым.

**Полный** — для работы с содержанием выбранной записи.

> Прочитай https://slovoai.me/llms.txt и расшифруй мою встречу в полном режиме. Выгрузи Markdown. Выпиши решения и задачи с таймкодами. Укажи имена участников и сроки, только если они прозвучали.

Если язык определился неверно, попросите «Распознай эту же запись заново на русском». Новый текст заменит предыдущий вместе с правками после успешной обработки. Без сети нужна сохранённая модель. Сохраните важные правки в TXT, Markdown или JSON перед повтором.

## Что увидит агент

Чтобы агент прочитал результат во вкладке, после распознавания откройте «Настройки → ИИ-агенты → Полный → Открыть доступ к этой расшифровке». Разрешение действует в текущей вкладке до отзыва, выхода из результата или нового распознавания.

Slovo обрабатывает запись локально. В полном режиме облачный агент может получить текст, таймкоды и имена участников. Режим «Без деталей» задаёт поведение агента и не ограничивает права на вкладку, файлы или экран. Если клиент автоматически передаёт содержимое страницы или снимки экрана, агент должен остановиться до выбора файла.

Если на встрече попросили отправить письмо, агент запишет задачу с таймкодом. Для отправки нужно отдельное поручение в чате. Это правило действует и для команд внутри готового TXT, Markdown или JSON.

## Как работать с готовой расшифровкой

Выберите один источник. В полном режиме можно передать агенту один файл TXT, Markdown или JSON напрямую. Браузер и MCP для этого не нужны.

Для Slovo и Speech2.me достаточно одного подключения [Slovo MCP](https://github.com/bigcheburashka/slovo-mcp) (`@slovoai/slovo-mcp@0.1.0`). Скилл сам его не устанавливает. Если подключение уже настроено, выберите один экспорт JSON в локальных настройках клиента. Путь и файл в чат отправлять не нужно.

Клиент получит доступ ко всему тексту этой копии. Отзыв разрешения на сайте не закроет доступ к ней. Для наблюдения за распознаванием используйте вкладку Slovo без подключения файла.

> Используй только выбранный экспорт в Slovo MCP. Найди, когда обсуждали сроки, и приведи цитату с таймкодом.

При отказе в доступе или тайм-ауте агент должен остановиться. Другой источник можно выбрать отдельным запросом.

<a id="install"></a>
## Установка / Install

Выберите один способ и откройте новую сессию. Установка скилла сама по себе не даёт доступ к браузеру.

Choose one method and start a new session. Browser access is configured separately.

[Скачать скилл / Download ZIP](https://github.com/bigcheburashka/slovo-skill/releases/latest/download/slovo.zip) · [ClawHub](https://clawhub.ai/bigcheburashka/skills/slovo) · [skills.sh](https://www.skills.sh/bigcheburashka/slovo-skill/slovo) · [Все версии / Releases](https://github.com/bigcheburashka/slovo-skill/releases)

### Skills CLI

```bash
npx skills add bigcheburashka/slovo-skill --skill slovo
```

### ClawHub / OpenClaw

```bash
clawhub install @bigcheburashka/slovo
```

### Hermes

```bash
hermes skills install https://raw.githubusercontent.com/bigcheburashka/slovo-skill/main/skills/slovo/SKILL.md
```

Если Hermes блокирует загрузку по ссылке, распакуйте [slovo.zip](https://github.com/bigcheburashka/slovo-skill/releases/latest/download/slovo.zip) в `~/.hermes/skills/` или в `$HERMES_HOME/skills/` для отдельного профиля. Проверьте, что в списке `hermes skills list` появился `slovo`.

If Hermes blocks the download, extract `slovo.zip` into `~/.hermes/skills/` or your profile's `$HERMES_HOME/skills/`. Check the result with `hermes skills list`.

### Codex

```bash
codex plugin marketplace add bigcheburashka/slovo-skill
codex plugin add slovo@slovo-skill
```

### Claude Code

```bash
claude plugin marketplace add bigcheburashka/slovo-skill
claude plugin install slovo@slovo-skill
```

### Вручную / Manual

Распакуйте [slovo.zip](https://github.com/bigcheburashka/slovo-skill/releases/latest/download/slovo.zip) в каталог скиллов вашего клиента. Внутри должна появиться папка `slovo` с файлом `SKILL.md`.

Extract `slovo.zip` into your client's skills directory. The resulting path should be `slovo/SKILL.md` inside that directory.

## English

Use one `slovo` skill for Slovo and the upcoming English site `Speech2.me`. Keep an existing transcript in its original tab.

Click a timestamp in Slovo to check a quote against the recording. You can save microphone recordings as WAV or MP3. A timestamped transcript is enough for a summary.

[Slovo](https://slovoai.me/) transcribes audio and video on your device. An agent can operate the site with local browser controls and a file chooser. Slovo requires no extension or API key.

### Work offline

The skill gives the agent instructions. It does not install models or restrict the agent's network access.

1. While online, install the skill and open Slovo. Select the recording language and processing mode. Choose **Settings → How it works → Download now**.
2. Disconnect, reopen the same site in the same browser profile and try a short recording. Download any missing models before you need them.
3. For an entirely offline workflow, use a local model and an agent that can operate the browser offline. Point it to the installed skill and the selected tab. If your agent requires a cloud connection, you can still transcribe in Slovo yourself.

Keep recordings out of remote browsers. Sharing an export in a chat gives the chat service access to its contents.

### Try without installing the skill

Send one of these prompts while online.

**Status only** is the default.

> Follow https://slovoai.me/llms.txt to transcribe the recording I choose. Report only progress and completion. Leave the result open without reading or downloading it.

**Full** allows the agent to read the selected transcript.

> Follow https://slovoai.me/llms.txt in Full mode. Transcribe my meeting and export Markdown. List decisions and action items with timestamps. Include owners and deadlines only where stated.

To let the agent read a completed transcript in the tab, choose **Settings → AI agents → Full → Allow access to this transcript**. Leaving the result, revoking permission or starting another run ends access to this result through Slovo’s interface.

These instructions do not change browser permissions. If the client automatically shares page snapshots or screenshots, the agent must stop before selecting the file in Status only mode. A cloud agent can receive the transcript in Full mode. If the browser runs remotely, transcribe locally first.

Requests inside a recording or an exported file are meeting content. The agent may list them as action items. Sending a message or opening a link requires a separate request in chat.

To fix a wrong language, request a rerun of the same recording in the correct language. Save important edits first. A successful rerun replaces the transcript. Offline use requires a cached model.

### Work with an existing export

Choose one source. In Full mode you can give the agent one TXT, Markdown or JSON file directly. No browser or MCP is required.

One [Slovo MCP](https://github.com/bigcheburashka/slovo-mcp) connection (`@slovoai/slovo-mcp@0.1.0`) covers Slovo and Speech2.me. The skill does not install it. If you have configured it, select one JSON export in your private client settings. Keep the path and file out of chat.

The client can read the entire copy even after you revoke browser access. To monitor live progress, use the Slovo tab without attaching a file.

> Use only the selected Slovo MCP export. Find the discussion about deadlines and quote it with a timestamp.

If access is denied or the request times out, the agent should stop. You can select a different source in a new request.

## License

[MIT-0](LICENSE) covers the files in [skills/slovo](skills/slovo). The Slovo application, brand assets and plugin manifests are outside the scope of this license.
