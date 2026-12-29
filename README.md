# Talking John — 64-bit revival

Updates & discussions: https://t.me/dfilin787_works_github

**English** | [Русский](#русский)

---

## English

A restored version of **Talking Bacteria John, John & John** (Outfit7, v1.0.2).
The original was built for armv7/armv7s and removed from the App Store, so it no longer runs on modern iOS.
This project recreates the same gameplay in Swift + UIKit: **arm64, iOS 15+**.

An unofficial fan port made to preserve the game. Not affiliated with or endorsed by Outfit7.
See [NOTICE.md](NOTICE.md) for rights information.

### Gameplay

- **Voice repeat** — the bacteria continuously listen to the microphone and repeat what you say, pitch-shifted by +9 semitones, as in the original. Speak and they listen; pause for a second and they repeat. A threshold filters background noise, so quiet phrase endings may be cut off.
- **Donut** — a randomly selected free bacterium eats a random donut, then multiplies. No more than two eat at once, and there are no more than six bacteria in total, as in the original.
- **Syringe** — inject it and all free bacteria go crazy together. The variation alternates for each injection: `crazy1` → `crazy2` → `crazy1`.
- **Pill** — appears in the center of the playfield and can be dragged and pushed with a finger. It passes through bacteria and kills them. It is not single-use; it disappears only after a long period of inactivity.
- **Swipe to push** — a bacterium flies away and laughs after being pushed several times. Tap a bacterium to pop it into bubbles (`explode`).
- Bacteria move around the playfield on their own, push one another, pass beneath the buttons, and stay inside the membrane.

### How it works

The original binary (armv7 slice) was analyzed with a disassembler. The behavior model was reconstructed from it and gameplay footage. Key mechanism mappings:

| Original | This project |
|---|---|
| `SoundAnimation`, `SoundsAnimation` | `Reaction` + `BacteriaView` |
| `soundFrameStart`, `playSoundForFrame:` | `soundFrameStart`, `frameSound` closure |
| `waitForSoundSync` | `syncGate` — a clip loops while its associated sound is playing |
| `repeatCount` | `repeats` / `minRepeats` |
| `PermutationGenerator` | `PermutationPicker`, `ReactionPool` |
| `BacteriaAnimView`, `AnimLayeredImage` | `BacteriaView` on `CADisplayLink` |
| `SpeakHereController`, `AQSoundPlayer` (AudioQueue) | `VoiceRecorder` on `AVAudioEngine` |
| `collision2D` | Pairwise repulsion in the movement engine |
| `maxAvailableBacterias` = 6 | Bacteria limit and simultaneous-eating counter |

Some sounds are longer than their clips (`laugh.wav` is 47 frames while its clip is 33), so the animation loops to match the sound duration — this is `waitForSoundSync`. For eating, the sound is trimmed to the clip length so the animation plays exactly once.

Pitch shifting uses **SoundTouch 2.3.3**, the same library and version as the original, preserving its distinctive tone (rather than using `AVAudioUnitTimePitch`).

The project does not include the original Facebook SDK from 2011, YouTube uploads via the obsolete ClientLogin, Mobclix ads, cross-promotion to dead URLs, or the `UIWebView` About screen.

### Project structure

```
TalkingJohn/Sources/     game code (Swift)
TalkingJohn/Support/     Objective-C++ SoundTouch wrapper
Vendor/SoundTouch/       SoundTouch 2.3.3 (LGPL 2.1)
Assets/Animations/       frame-by-frame character clips
Assets/Sounds/           sound effects
Assets/UI/               buttons, background, icons
tools/                   project checks and IPA analysis tools
.github/workflows/       IPA builds on macOS runners
```

### Build

For a local build, you need macOS with Xcode 15+ and [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
brew install xcodegen
xcodegen generate
xcodebuild -project TalkingJohn.xcodeproj -scheme TalkingJohn \
  -configuration Release -sdk iphoneos -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO build
```

Without a Mac, builds run in GitHub Actions (`.github/workflows/build.yml`): every push builds an arm64 IPA and uploads it to the workflow run's artifacts. **You can also download the IPA from the repository's [Releases](https://github.com/dfilin787/Talking-bacteria-John-64-bits/releases)**; it is available there as well as in the build artifacts. No signing is performed. Install the IPA with AltStore, Sideloadly, or TrollStore.

Checks that do not require Xcode (any OS; Python 3 required):

```bash
python tools/check_all.py
```

This verifies the project, checks internal Swift references, searches for stray symbols in text, and runs unit tests for frame-by-frame animation logic.

### Installation

Download the ready-to-install IPA either from the CI build artifacts or from [Releases](https://github.com/dfilin787/Talking-bacteria-John-64-bits/releases). Sign it with your own certificate using [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io), or install it on a device with TrollStore. The app is not published on the App Store.

### Licenses

- **This project's code** — MIT; see [LICENSE](LICENSE).
- **SoundTouch 2.3.3** (`Vendor/SoundTouch/`) — LGPL 2.1, © Olli Parviainen. Full text: `Vendor/SoundTouch/LICENSE.TXT`.
- **Artwork, animations, sounds, character, and name** belong to Outfit7 Limited and are included in this repository only to preserve the game. The MIT license **does not apply** to them. See [NOTICE.md](NOTICE.md).

### Author

[@dfilin787](https://github.com/dfilin787) — game code, original analysis, and builds.

---

## Русский

[↑ Наверх](#talking-john--64-bit-revival) · [English](#english)

Восстановленная версия **Talking Bacteria John, John & John** (Outfit7, v1.0.2).
Оригинал был собран для armv7/armv7s и удалён из App Store, поэтому не запускается на современной iOS.
В этом проекте тот же игровой процесс заново реализован на Swift + UIKit: **arm64, iOS 15+**.

Неофициальный фанатский порт для сохранения игры. Проект не связан с Outfit7 и не одобрен компанией.
Подробнее о правах — в [NOTICE.md](NOTICE.md).

### Геймплей

- **Повтор голоса** — бактерии постоянно слушают микрофон и повторяют сказанное с повышением тона на 9 полутонов, как в оригинале. Говоришь — слушают, замолчал на секунду — повторяют. Порог отсекает фоновый шум, тихие края фразы могут обрезаться.
- **Пончик** — случайная свободная бактерия ест случайный пончик, затем делится (`multiply`). Одновременно едят не больше двух бактерий, всего их не больше шести — как в оригинале.
- **Шприц** — после укола все свободные бактерии сходят с ума хором. Вариация чередуется при каждом уколе: `crazy1` → `crazy2` → `crazy1`.
- **Таблетка** — появляется в центре поля, её можно тащить и толкать пальцем. Она пролетает сквозь бактерий и убивает их. Таблетка не одноразовая и исчезает только после долгого бездействия.
- **Толчок свайпом** — бактерия отлетает и после нескольких толчков смеётся. Тап по бактерии лопает её пузырями (`explode`).
- Бактерии сами перемещаются по полю, отталкиваются друг от друга, проходят под кнопками и не выходят за пределы мембраны.

### Как это работает

Оригинальный бинарник (armv7-слайс) разобран дизассемблером, модель поведения восстановлена по нему и по видео геймплея. Соответствие ключевых механизмов:

| Оригинал | Здесь |
|---|---|
| `SoundAnimation`, `SoundsAnimation` | `Reaction` + `BacteriaView` |
| `soundFrameStart`, `playSoundForFrame:` | `soundFrameStart`, замыкание `frameSound` |
| `waitForSoundSync` | `syncGate` — клип зацикливается, пока звучит привязанный звук |
| `repeatCount` | `repeats` / `minRepeats` |
| `PermutationGenerator` | `PermutationPicker`, `ReactionPool` |
| `BacteriaAnimView`, `AnimLayeredImage` | `BacteriaView` на `CADisplayLink` |
| `SpeakHereController`, `AQSoundPlayer` (AudioQueue) | `VoiceRecorder` на `AVAudioEngine` |
| `collision2D` | Попарное отталкивание в моторе движения |
| `maxAvailableBacterias` = 6 | Лимит бактерий и счётчик одновременной еды |

Некоторые звуки длиннее клипов (`laugh.wav` — 47 кадров при клипе в 33), поэтому анимация зацикливается на время звучания — это и есть `waitForSoundSync`. Для еды звук обрезается по длине клипа, чтобы анимация прошла ровно один раз.

Для изменения высоты тона используется **SoundTouch 2.3.3** — та же библиотека и версия, что в оригинале, поэтому характерный тембр сохранён (вместо `AVAudioUnitTimePitch`).

Из оригинала не переносились Facebook SDK 2011 года, загрузка на YouTube через устаревший ClientLogin, реклама Mobclix, кросс-промо на неработающие URL и экран About на `UIWebView`.

### Структура проекта

```
TalkingJohn/Sources/     игровой код (Swift)
TalkingJohn/Support/     Objective-C++ обёртка SoundTouch
Vendor/SoundTouch/       SoundTouch 2.3.3 (LGPL 2.1)
Assets/Animations/       покадровые клипы персонажа
Assets/Sounds/           звуковые эффекты
Assets/UI/               кнопки, фон, иконки
tools/                   проверки проекта и инструменты разбора IPA
.github/workflows/       сборка IPA на macOS-раннере
```

### Сборка

Для локальной сборки нужна macOS с Xcode 15+ и [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
brew install xcodegen
xcodegen generate
xcodebuild -project TalkingJohn.xcodeproj -scheme TalkingJohn \
  -configuration Release -sdk iphoneos -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO build
```

Если Mac нет, сборки выполняются в GitHub Actions (`.github/workflows/build.yml`): каждый push собирает IPA для arm64 и загружает её в артефакты запуска workflow. **IPA также можно скачать со страницы [Releases](https://github.com/dfilin787/Talking-bacteria-John-64-bits/releases)** — она доступна там наряду с артефактами сборки. Подпись не выполняется; установите IPA через AltStore, Sideloadly или TrollStore.

Проверки без Xcode (работают на любой ОС, нужен Python 3):

```bash
python tools/check_all.py
```

Команда проверяет проект и внутренние ссылки Swift, ищет посторонние символы в тексте и запускает юнит-тесты логики покадровой анимации.

### Установка

Готовую IPA можно скачать из артефактов CI или со страницы [Releases](https://github.com/dfilin787/Talking-bacteria-John-64-bits/releases). Подпишите её своим сертификатом через [AltStore](https://altstore.io) или [Sideloadly](https://sideloadly.io), либо установите её на устройство с TrollStore. Приложение не публикуется в App Store.

### Лицензии

- **Код проекта** — MIT, см. [LICENSE](LICENSE).
- **SoundTouch 2.3.3** (`Vendor/SoundTouch/`) — LGPL 2.1, © Olli Parviainen. Полный текст: `Vendor/SoundTouch/LICENSE.TXT`.
- **Арт, анимации, звуки, персонаж и название** принадлежат Outfit7 Limited и размещены в репозитории только для сохранения игры. Лицензия MIT на них **не распространяется**. См. [NOTICE.md](NOTICE.md).

### Автор

[@dfilin787](https://github.com/dfilin787) — игровой код, разбор оригинала и сборки.
