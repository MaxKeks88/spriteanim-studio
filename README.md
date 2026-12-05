# SpriteAnim Studio

Локальное приложение для Windows, которое превращает картинку персонажа в
спрайтовые анимации: генерирует изображения и кадры через **ComfyUI**, убирает
фон, собирает спрайт-листы и устанавливает анимации в **Godot 4** и **Unity**.
Интерфейс полностью переводится на **русский и английский** язык.

A local Windows app that turns a character image into sprite animations: it
generates images and frames with **ComfyUI**, removes backgrounds, builds sprite
sheets and installs animations into **Godot 4** and **Unity**. The whole UI is
available in **Russian and English**.

> **Важно:** разработчик настоятельно рекомендует писать промпты через кнопку
> **«Промпт агентом»**. Агент собирает запрос по официальному руководству
> (структура промпта, камера, звук, референсы), поэтому качество получается
> **в разы выше**, чем у короткого ручного промпта.

> **Important:** the developer strongly recommends using the **“Prompt with
> agent”** button. The agent builds the request following the official prompt
> guide (structure, camera, sound, references), so the result is **much better**
> than with a short hand-written prompt.

---

## Возможности / Features

| Русский | English |
|---|---|
| **Изображения** — генерация по промпту, до 5 референсов, форматы 1:1, 16:9, 9:16, 4:3, 3:4 | **Images** — generate from a prompt, up to 5 reference images, 1:1, 16:9, 9:16, 4:3, 3:4 |
| **Убрать фон** — прозрачный PNG одной кнопкой | **Remove background** — transparent PNG in one click |
| **Анимация** — спрайтовый цикл или одно действие, выбор цвета подложки, обрезка кадра, видео и кадры PNG | **Animation** — sprite loop or one-shot, backdrop color, frame trimming, video and PNG frames |
| **Цвет подложки** — выбранный цвет подставляется и в промпт, и в кадр; вырезание работает по фактическому ровному фону, даже если модель ошиблась цветом | **Backdrop color** — the chosen color goes into both the prompt and the frame; keying follows the actual flat background even if the model picked another color |
| **Пресеты клипов** — 12 готовых вариантов (стойка, атака, ульта, удар, оглушение, победа, две смерти, радость, три бытовых действия) подставляют промпт, имя и длительность; есть «Свой вариант» | **Clip presets** — 12 ready variants (idle, attack, ultimate, hit, stun, victory, two deaths, joy, three fidgets) fill in the prompt, name and duration; a “Custom” option is included |
| **Промпт по-русски** — кнопка RU/EN у «Сгенерировать» показывает английский промпт по-русски и возвращает обратно | **Prompt in Russian** — an RU/EN button near Generate shows the English prompt in Russian and switches back |
| **Готовый спрайт-лист** — лист сохраняется в `output/sheets` вместе с JSON | **Finished sprite sheet** — the sheet is saved to `output/sheets` with its JSON |
| **Проверка листа** — альфа, обрезанные края и пустые кадры до сохранения | **Sheet check** — alpha, clipped edges and empty frames before saving |
| **Pivot и поля** — точка привязки снизу по центру и запас 0–2 px в ячейке, всё в JSON | **Pivot and padding** — bottom-centre pivot and 0–2 px cell padding, stored in JSON |
| **Импорт-пресеты** — подсказки настроек для Unity 6 и Godot 4 прямо у листа | **Import presets** — Unity 6 and Godot 4 settings hints next to the sheet |
| **Поле вокруг персонажа** — 0–35% пустого места, чтобы меч и прыжок не обрезались краем кадра | **Character margin** — 0–35% of empty space so a sword or a jump never hits the frame edge |
| **Апскейл** — отдельная вкладка между анимацией и листом: кадры увеличиваются в 2–4 раза (Real-ESRGAN), альфа сохраняется | **Upscale** — its own tab between animation and sheet: frames are scaled ×2–×4 (Real-ESRGAN) with alpha preserved |
| **Сравнение до/после** — ползунок по первому кадру показывает, что дал апскейл | **Before/after compare** — a slider over the first frame shows what the upscale actually did |
| **Память прогонов** — у прогонов видна пометка «×2», готовый апскейл открывается без повторного счёта, сохранённые листы — отдельным списком | **Run memory** — runs show a “×2” badge, a finished upscale opens without recomputing, and saved sheets are listed separately |
| **С телефона** — телефон находит студию по сети и открывает её интерфейс; LAN, брандмауэр и APK в настройках | **From phone** — the phone finds the studio on the network and opens its UI; LAN, firewall and APK live in Settings |
| **Запуск ComfyUI** — при старте приложение проверяет его и предлагает запустить в фоне; при выходе спрашивает, закрыть фоновый ComfyUI или оставить; есть галочка автозапуска | **ComfyUI start** — checked at startup with a “start in background” dialog; on exit it asks whether to stop the background ComfyUI or keep it; auto-start is a checkbox |
| **Спрайт-лист** — встроенный редактор: сетка, поля, выравнивание, установка в Godot 4 и Unity | **Sprite sheet** — built-in editor: grid, padding, alignment, install into Godot 4 or Unity |
| **Промпт агентом** — локальная модель пишет промпт по вашему описанию и видит исходную картинку | **Prompt with agent** — a local model writes the prompt from your brief and can see the source image |
| **Голосовой ввод** — русская модель GigaAM v3, работает локально (скачивается из настроек) | **Voice input** — Russian GigaAM v3 model, runs locally (downloaded from Settings) |
| **История** — все прогоны с параметрами и кнопкой «Повторить» | **History** — every run with parameters and a Repeat button |
| **MCP-сервер** — Claude Code, Codex, VS Code и другие агенты могут управлять приложением | **MCP server** — Claude Code, Codex, VS Code and other agents can drive the app |
| **Обновления** — приложение проверяет новые версии на GitHub; жёлтая кнопка у «Настройки» и установка в один клик | **Updates** — checks GitHub for new versions; a yellow button next to Settings and one-click install |
| **Три темы** — тёмная фиолетовая, палитра Sprite Sheet Maker, светлая бордовая | **Three themes** — dark violet, Sprite Sheet Maker palette, light burgundy |

Интерфейс: переключатель **RU / EN** в шапке рядом с «Настройки». Язык
запоминается, редактор спрайт-листа переключается вместе с приложением.

UI language: the **RU / EN** switch in the header next to Settings. The choice is
remembered, and the sprite-sheet editor follows the app language.

---

## Требования / Requirements

- **Windows 10/11 x64**. Окно приложения — WebView2 (в Windows 11 уже есть).
- **ComfyUI** — на `127.0.0.1:8188`. Запускать заранее не обязательно:
  приложение проверит его при старте и предложит запустить в фоне
  (галочка автозапуска — в настройках или в этом окне).
- Модели скачиваются из **Настройки → Модели** (Qwen Image 2.1, MiniMax H3,
  агент Gemma 4 12B). Нужны свободные ~60 ГБ и видеопамять под модели.
  Приложение сохраняет модели в папку самого ComfyUI. Если модели лежат в другой
  папке, укажите её в настройках ComfyUI (Comfy Desktop — «папки моделей»,
  portable — `extra_model_paths.yaml`) — приложение увидит эти пути.
- Голосовой ввод необязателен: движок и модель (278 МБ) скачиваются из
  **Настройки → Голосовой ввод**.

- **Windows 10/11 x64**. The app window uses WebView2 (included in Windows 11).
- **ComfyUI** on `127.0.0.1:8188`. You do not have to start it beforehand:
  the app checks it at startup and offers to start it in the background
  (auto-start checkbox in Settings or in that dialog).
- Models are downloaded from **Settings → Models** (Qwen Image 2.1, MiniMax H3,
  the Gemma 4 12B agent). Expect ~60 GB of disk and enough VRAM.
  The app saves models into ComfyUI’s own models folder. If your models live
  elsewhere, point ComfyUI to that folder (Comfy Desktop model folders, or
  `extra_model_paths.yaml` for portable) — the app uses ComfyUI’s paths.
- Voice input is optional: the engine and model (278 MB) are downloaded from
  **Settings → Voice input**.

---

## Установка / Install

В папке **`Install`** лежит готовый установщик:

```
Install\SpriteAnimStudio-Setup-0.4.16.exe
```

1. Запустите его — права администратора не нужны, ставится в профиль пользователя.
2. Установите (ярлык появится в меню «Пуск»).
3. Откройте **SpriteAnim Studio** — ComfyUI можно не запускать заранее: приложение
   предложит запустить его в фоне (или включите автозапуск галочкой).
4. В настройках скачайте недостающие модели, при желании — голос.

The ready-to-use installer is in the **`Install`** folder:

```
Install\SpriteAnimStudio-Setup-0.4.16.exe
```

1. Run it — no administrator rights are needed, it installs into your user profile.
2. Finish the installation (a Start menu shortcut is created).
3. Open **SpriteAnim Studio** — ComfyUI does not have to be started beforehand:
   the app offers to start it in the background (or set the auto-start checkbox).
4. In Settings, download any missing models and optionally the voice model.

### Запуск из исходников / Run from source

```
python -m pip install -r desktop/requirements.txt
python desktop/main.py
```

Нужен Python 3.11+. Настольное окно: `desktop/main.py`, старый браузерный
запуск: `Запуск.vbs`.

Python 3.11+ is required. Desktop window: `desktop/main.py`; the old
browser-based launcher: `Запуск.vbs`.

### Сборка установщика / Build the installer

```
python desktop/build.py
"%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe" desktop\SpriteAnimStudio.iss
```

Результат — `desktop/dist/SpriteAnimStudio-Setup-0.4.16.exe`.

Output: `desktop/dist/SpriteAnimStudio-Setup-0.4.16.exe`.

---

## Обновления / Updates

Приложение при запуске проверяет последний релиз на GitHub. Если версия новее,
рядом с «Настройки» появляется **круглая жёлтая кнопка со стрелкой**. Клик по ней
сразу скачивает установщик из релиза и показывает рядом небольшой прогресс
(проценты, мегабайты, скорость). После загрузки установщик запускается сам,
приложение закрывается, тихо обновляется и снова открывается — заходить в
настройки и нажимать что-то ещё не нужно. Те же кнопки остались в
**Настройки → 5. Обновление**.

Чтобы выпустить обновление: поднимите `APP_VERSION` в `server.py`, соберите
установщик и создайте релиз с тегом `vX.Y.Z`, приложив
`SpriteAnimStudio-Setup-X.Y.Z.exe`. Приложение читает `/releases/latest`.

On startup the app checks the latest GitHub release. If a newer version exists,
a **round yellow arrow button** appears next to Settings. Clicking it downloads
the release installer right away and shows a small progress panel (percent,
megabytes, speed). The installer then starts by itself, the app closes, updates
silently and opens again — no Settings trip and no extra clicks. The same controls
are still available in **Settings → 5. Update**.

To publish an update: bump `APP_VERSION` in `server.py`, build the installer and
create a release tagged `vX.Y.Z` with `SpriteAnimStudio-Setup-X.Y.Z.exe`
attached. The app reads `/releases/latest`.

---

## Куда сохраняются результаты / Where results are saved

Всё копируется в папку из **Настройки → Куда сохранять**:

```
output/
  images/<прогон>/          картинки PNG
  background/<прогон>/      PNG с прозрачностью
  animation/<имя>/<прогон>/ видео, frames/ и rgba/
  upscaled/<прогон>/rgba/   увеличенные кадры PNG
  sheets/<имя>-<время>/     готовый спрайт-лист PNG + JSON
```

Кнопка **«⤓ Сохранить в папку»** под собранным листом кладёт его в `sheets/`.

Everything is copied to the folder chosen in **Settings → Save folder**. The
**“Save to folder”** button under the assembled sheet stores it under `sheets/`.
Upscaled frames go to `upscaled/`.

## Ноды ComfyUI / ComfyUI nodes

Воркфлоу анимации использует две собственные ноды — они лежат в
`comfy_nodes/sprite_anim_nodes/`:

- **SpriteChromaKey** — убирает ровный цветной фон и чистит кайму, отдаёт
  прозрачный RGBA;
- **SpriteLoopTrim** — оставляет ровно один цикл или одно действие из клипа,
  убирает кадры-дубли.

Программа **ставит их сама**: как только ComfyUI отвечает, пакет копируется в его
`custom_nodes`, а ComfyUI, запущенный приложением, перезапускается. Состояние видно
в **Настройки → ComfyUI → Ноды для анимации**; там же кнопки «⤓ Установить ноды»,
«📁 Папка custom_nodes…» и «↻ Перезапустить ComfyUI» — на случай, если ComfyUI
установлен отдельно или его папку не удалось найти. Подробности и параметры — в
[comfy_nodes/sprite_anim_nodes/README.md](comfy_nodes/sprite_anim_nodes/README.md).

The animation workflow needs two custom nodes, shipped in
`comfy_nodes/sprite_anim_nodes/`:

- **SpriteChromaKey** — removes a flat colored background and cleans the edge,
  outputs transparent RGBA;
- **SpriteLoopTrim** — keeps exactly one loop or one action, drops duplicate
  frames.

The app **installs them by itself**: as soon as ComfyUI responds, the pack is copied
into its `custom_nodes`, and a ComfyUI started by the app is restarted. The state is
shown in **Settings → ComfyUI → Animation nodes**, with the “⤓ Install nodes”,
“📁 custom_nodes folder…” and “↻ Restart ComfyUI” buttons for a separate ComfyUI
install or when its folder cannot be found. Details are in
[comfy_nodes/sprite_anim_nodes/README.md](comfy_nodes/sprite_anim_nodes/README.md).

---

## MCP для агентов / MCP for agents

`mcp/studio_mcp.py` — stdio-сервер, который проксирует вызовы в запущенное
приложение. Инструменты: `studio_status`, `generate_image`,
`generate_animation`, `remove_background`, `agent_prompt`, `job_status`,
`wait_job`, `list_runs`. Подключение к Claude Code, Codex и VS Code —
в [mcp/README.md](mcp/README.md).

`mcp/studio_mcp.py` is a stdio server that proxies calls into the running app.
Tools: `studio_status`, `generate_image`, `generate_animation`,
`remove_background`, `agent_prompt`, `job_status`, `wait_job`, `list_runs`.
Setup for Claude Code, Codex and VS Code is in [mcp/README.md](mcp/README.md).

---

## Структура / Layout

```
server.py          HTTP-сервер, графы ComfyUI, агент, голос, настройки
ui/                интерфейс: index.html, sheet.html, i18n.js
sheet_py/          бэкенд редактора спрайт-листа (Godot/Unity)
desktop/           настольное окно (pywebview + WebView2), сборка, .iss
mcp/               MCP-сервер и инструкции
voice/             обвязка голосового ввода (движок и модель скачиваются)
assets/ prompts/ workflows/ skills/   данные для генерации и агента
comfy_nodes/       кастомные ноды ComfyUI (SpriteChromaKey, SpriteLoopTrim)
docs/              проектная документация
Install/           готовый установщик
```

---

## Лицензия / License

Код — **MIT** (файл [`LICENSE`](LICENSE)): используйте, меняйте и распространяйте
с сохранением уведомления об авторстве. Программа распространяется бесплатно;
при установке показывается соглашение [`desktop/EULA.txt`](desktop/EULA.txt).
ComfyUI, модели и другие сторонние компоненты работают по своим лицензиям —
см. [`THIRD-PARTY.md`](THIRD-PARTY.md).

The code is **MIT** (see [`LICENSE`](LICENSE)): use, modify and redistribute it
with the copyright notice. The app is free; the installer shows the
[`EULA`](desktop/EULA.txt). ComfyUI, the models and other third-party components
keep their own licenses — see [`THIRD-PARTY.md`](THIRD-PARTY.md).


---

## С телефона / From phone

Всё то же самое можно делать с телефона. Готовое Android-приложение лежит в
папке [`android-apk/`](android-apk/): `SpriteAnimStudio-Android-0.4.1.apk`
(0,89 МБ). **Перед запуском приложения обязательно запустите на компьютере
ComfyUI** (и студию): без него приложение покажет «ComfyUI не запущен» и не
откроет интерфейс. Установите APK и нажмите «Найти компьютер в сети»;
обновления для телефона — в «Настройки → Обновление». Подробности —
[`android-apk/README.md`](android-apk/README.md).

All of this can also be done from a phone. The ready APK is in
[`android-apk/`](android-apk/): `SpriteAnimStudio-Android-0.4.1.apk` (0.89 MB).
**ComfyUI must be running on the PC before you start the app** — otherwise it
shows "ComfyUI is not running" and does not open the interface. Install the APK
and tap "Find computer on the network"; phone updates are in
"Settings → Update". Details: [`android-apk/README.md`](android-apk/README.md).
