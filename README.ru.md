<p align="center">
  <a href="https://systemAdmin-ai.github.io/NotchDeck/">
    <img src="docs/assets/hero-ru.png" alt="NotchDeck — компактный центр управления вокруг чёлки MacBook">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Apple_Silicon-arm64-000000?logo=apple&logoColor=white" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/license-MIT-3ddc97" alt="MIT">
  <img src="https://img.shields.io/badge/Preview-2.1.1-63e6d2" alt="Preview 2.1.1">
  <a href="https://github.com/systemAdmin-ai/NotchDeck/actions/workflows/build.yml"><img src="https://github.com/systemAdmin-ai/NotchDeck/actions/workflows/build.yml/badge.svg" alt="Build and tests"></a>
</p>

<p align="center">
  <a href="https://github.com/systemAdmin-ai/NotchDeck/releases/latest/download/NotchDeck.dmg"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-DMG-3ddc97?style=for-the-badge&logo=apple&logoColor=white" alt="Скачать DMG"></a>
  <a href="https://systemAdmin-ai.github.io/NotchDeck/"><img src="https://img.shields.io/badge/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-0b0e14?style=for-the-badge&logo=gitbook&logoColor=63e6d2" alt="Документация"></a>
  <a href="https://systemAdmin-ai.github.io/NotchDeck/demo.html"><img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D0%B5_%D0%B4%D0%B5%D0%BC%D0%BE-0b0e14?style=for-the-badge&logo=html5&logoColor=63e6d2" alt="Интерактивное демо"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/English-0b0e14?style=for-the-badge" alt="English"></a>
</p>

> **Preview 2.1.1.** Приложение ещё развивается. Сборка проверена на macOS 27,
> Apple Silicon. Нужен macOS 14 или новее, Intel не поддерживается этим релизом.
> Developer ID и нотариализации Apple пока нет — это явно отмечено в инструкции установки.

## Режим клавиатуры (разрабатываемая версия 2.1)

Отдельная кнопка клавиатуры включает Alt+Shift и замену левого Ctrl на Command для внешних USB- и Bluetooth-клавиатур. Авторежим включает функцию при подключении клавиатуры. Ручное выключение сохраняется после переподключения и перезапуска. Зелёная подсветка означает подтверждённое переназначение; оранжевая — исключение или проблему настройки.

Откройте **Настройки → Клавиатура Windows**, чтобы настроить авторежим и разрешить мониторинг ввода. Перед включением закройте отдельный DeskBridge. Встроенная клавиатура и правый Ctrl сохраняют обычное поведение; терминалы и удалённые сессии исключены из замены Ctrl. Функция доступна в сборке разработки, но ещё не входит в опубликованный релиз 2.0.1 и появится в следующем. [Спецификация](docs/specs/KEYBOARD-MODE.md).

## Установка

Нужны Mac на Apple Silicon (M1 и новее) и macOS 14 или новее. Intel не поддерживается.

### Способ 1 — одной командой (рекомендуется)

```bash
curl -fsSL https://raw.githubusercontent.com/systemAdmin-ai/NotchDeck/main/scripts/install.sh | bash
```

Скрипт берёт архив последнего релиза, сверяет SHA256 с опубликованным `SHA256SUMS.txt`,
распаковывает в `/Applications` и запускает приложение. Окна «приложение не проверено»
не будет: файл скачан не браузером, поэтому метка карантина не ставится. Gatekeeper
и SIP не отключаются.

### Способ 2 — Homebrew

```bash
brew install --cask systemAdmin-ai/notchdeck/notchdeck
```

Обновление — `brew upgrade --cask notchdeck`, удаление — `brew uninstall --cask notchdeck`.
Каск скачивает DMG, поэтому карантин снимается флагом:

```bash
brew install --cask --no-quarantine systemAdmin-ai/notchdeck/notchdeck
```

### Способ 3 — DMG вручную

1. Открой [последний релиз](https://github.com/systemAdmin-ai/NotchDeck/releases/latest)
   и скачай `NotchDeck-<версия>-AppleSilicon.dmg`.
2. Открой DMG и перетащи **NotchDeck.app** в **Applications / Программы**.
3. Запусти приложение из Applications.

Приложение подписано локальным сертификатом, без Developer ID и без нотариализации Apple,
поэтому первый запуск macOS может заблокировать. Если появилось окно «не удаётся проверить
приложение», открой **Системные настройки → Конфиденциальность и безопасность**, найди
строку про NotchDeck и нажми **«Всё равно открыть»**. Это стандартный путь Apple:
[инструкция](https://support.apple.com/en-us/102445). Не отключай Gatekeeper и SIP
и не удаляй карантин вручную — решение о запуске принимает пользователь, а не скрипт.

### После установки

- Пройди короткое знакомство: язык интерфейса, затем предложение разрешений.
  Разрешения необязательны — панель и метрики работают сразу, без них молчат только
  замена индикаторов яркости/громкости, снимки, запись и голос.
  Что и зачем: [первый запуск и разрешения](docs/GETTING_STARTED.ru.md).
- Обновление: повтори команду установки (способ 1) или `brew upgrade --cask notchdeck`.
  Настройки и разрешения сохраняются.
- Удаление: перетащи приложение в Корзину; настройки при желании сотри командой
  `defaults delete com.notchdeck.app`.

### Если собираешь сам

Если собираешь сам, сначала создай локальный сертификат подписи — иначе сборка будет
ad-hoc и разрешение «Универсальный доступ» слетит после первой же пересборки:

```bash
./scripts/setup-signing.sh
./build.sh
```

Тот же механизм отдельным репозиторием, пригодным для любого проекта:
[systemAdmin-ai/macos-local-codesign](https://github.com/systemAdmin-ai/macos-local-codesign).

## Где скачивать

NotchDeck распространяется ровно из трёх мест:

- **Релизы** — https://github.com/systemAdmin-ai/NotchDeck/releases
- **Homebrew** — `brew install --cask systemAdmin-ai/notchdeck/notchdeck`
- **Этот сайт** — https://systemAdmin-ai.github.io/NotchDeck/

Эталонная страница с тем же списком и шагами проверки: [Discussions → Официальные сборки](https://github.com/systemAdmin-ai/NotchDeck/discussions/1).

Платной, «активированной» или «взломанной» версии не существует: приложение бесплатное
и под MIT, ломать в нём нечего. Если NotchDeck предлагает другой сайт — это перепаковка,
и за её содержимое мы не отвечаем.

К каждому релизу приложен `SHA256SUMS.txt`. Проверьте скачанный файл до первого запуска:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

Если сумма не совпала — файл изменён. Напишите нам, а не запускайте его: см.
[SECURITY.md](SECURITY.md).

Проверка необязательна и для установки не нужна. Если хочется убедиться, что файл наш:

```sh
# файл контрольных сумм подписан, ключ лежит в репозитории (notchdeck.pub) и на сайте
minisign -Vm SHA256SUMS.txt -x SHA256SUMS.txt.minisig -P RWTxeYVtAcbWJm9DCTQ9eY/sbTmz789D2/SfZMwsjl+StuA/4LYVoVp8

# или спросить GitHub: файл выпущен релизным workflow этого репозитория
gh attestation verify NotchDeck.dmg --repo systemAdmin-ai/NotchDeck
```

## Что умеет

- Раскрывает компактную панель при наведении на чёлку и сворачивает при уходе курсора.
- Интерфейс на русском и английском: язык выбирается на первом экране знакомства или в «Настройках → Общие» и применяется сразу.
- Показывает RAM, батарею, CPU, сеть с КБ/с и МБ/с и другие выбираемые показатели.
- Заменяет индикатор яркости и громкости мягким неоновым свечением после выдачи доступа к клавишам.
- Показывает зелёный пробегающий импульс при подключении питания и красные предупреждения по настраиваемым порогам.
- Открывает компактный плеер при воспроизведении. Обложки зависят от поддержки приложения-плеера.
- Записывает экран с выбором области, микрофона и системного звука; на красной кнопке виден таймер.
- Хранит быстрые заметки локально, запускает выбранные пользователем приложения.
- Сохраняет отдельные профили «Мой профиль», «Работа», «Видео» и «Запись»: приложения, кнопки, показатели и дизайн.
- Позволяет копировать, переименовывать и удалять профили. Текущая конфигурация сохраняется при обновлении.
- Предлагает восемь оформлений: Авто, Светлый, Тёмный, Стекло, Графит, Полночь, Сияние и Неон.
- Мягко пульсирует при низком заряде. Неон усиливается на светлом фоне при наличии доступа к экрану; без него используется базовое свечение.
- Объясняет первый запуск в четырёх шагах. История буфера и автозапуск выключены до выбора пользователя.

## Новое в 2.0

[Изменения релиза](docs/RELEASE_2.0.md) · [Профили](docs/V2_PROFILES.md).

Дизайн «Авто» использует стекло и тему macOS. Адаптация **неонового ореола** отдельно анализирует узкую полосу фона при уже выданном доступе к экрану. Кадры не сохраняются.

## Скриншоты

Ниже — **рендеры компонентов версии 2.0 с демонстрационными данными**.
Личных приложений, статусов VPN и пользовательских настроек на них нет.
На чистой установке пользователь сам выбирает приложения и показатели.

![Панель в чёлке](docs/screenshots/01-panel.png)

Индикаторы яркости и громкости заменяют системный HUD после выдачи доступа.
Подключение питания и предупреждения показываются отдельным свечением.
Ниже — крупные планы индикаторов и анимация яркости:

![Переключение профилей](docs/screenshots/profiles-v2.gif)

| Работа | Видео | Запись |
|---|---|---|
| ![Работа](docs/screenshots/08-profile-work.png) | ![Видео](docs/screenshots/09-profile-video.png) | ![Запись](docs/screenshots/10-profile-recording.png) |

**Неон яркости**

![Анимация индикатора яркости](docs/screenshots/neon-brightness.gif)

**Неон громкости**

![Анимация индикатора громкости](docs/screenshots/neon-volume.gif)

**Подключение питания**

![Пробегающий заряд](docs/screenshots/neon-charge.gif)

| Индикатор яркости | Индикатор громкости |
|---|---|
| ![Яркость](docs/screenshots/02-hud-brightness.png) | ![Громкость](docs/screenshots/03-hud-volume.png) |
| **Предупреждение о памяти** | **Импульс при подключении питания** |
| ![Предупреждение](docs/screenshots/04-alert-memory.png) | ![Зарядка](docs/screenshots/05-charge-pulse.png) |

<details>
<summary>Настройки → Дизайн — содержимое вкладки</summary>

![Настройки оформления](docs/screenshots/06-settings-design.png)

</details>

<details>
<summary>Первый запуск — окно целиком</summary>

![Знакомство с NotchDeck](docs/screenshots/07-onboarding.png)

</details>

## Как пользоваться

| Действие | Что сделать |
|---|---|
| Открыть панель | Навести курсор на чёлку; запасной путь — значок NotchDeck в строке меню |
| Добавить приложение | Шестерёнка → Приложения → Добавить приложение |
| Изменить кнопки и дизайн | Шестерёнка → Кнопки / Дизайн |
| Быстро отредактировать | Долгое нажатие на плитку → скрыть / вернуть → Готово |
| Записать экран | Запись → выбрать звук и область → Начать; красная кнопка с таймером останавливает |
| Найти запись | Папка из настроек → вкладка «Запись» (по умолчанию Рабочий стол → Screenshots) |
| Проверить анимации | Меню NotchDeck → Быстрый тест чёлки; тест зарядки — Настройки → Поведение |
| Повторить онбординг | Меню NotchDeck → Знакомство с NotchDeck |

Подробнее: [первый запуск и разрешения](docs/GETTING_STARTED.ru.md).

## Сборка из исходников

Нужны Mac с Apple Silicon, macOS 14 или новее и Xcode Command Line Tools с SDK macOS 26+.

```bash
git clone https://github.com/systemAdmin-ai/NotchDeck.git
cd NotchDeck
./build.sh
open Build/NotchDeck.app
```

Для установки скопируй приложение из `Build` в `Applications`.
Необходимая сторонняя библиотека включена исходниками; зависимости не скачиваются во время сборки.

Один раз создай локальный сертификат подписи — `./scripts/setup-signing.sh`.
Зачем и что он делает: раздел «Если собираешь сам» в установке выше и
[спека](specs/2026-11-18-локальный-сертификат-для-любого-мака.md).

```bash
./scripts/check.sh       # Проверки модели, клавиш и HUD
./scripts/package.sh     # DMG, ZIP приложения и SHA256SUMS в Dist
```

## Ограничения

Температура и управление яркостью могут зависеть от модели Mac. Метаданные
плееров и VPN-статусы зависят от установленных приложений. Для медиа используется
частный API macOS через mediaremote-adapter; поведение может измениться после
обновления ОС. Перенос чужих значков из строки меню не выполняется: NotchDeck
показывает собственные статусы, а системные значки пользователь настраивает в macOS.

## Участие и лицензия

[Сообщить об ошибке](https://github.com/systemAdmin-ai/NotchDeck/issues/new) — укажи
версию приложения, macOS и шаги воспроизведения. Удаляй личные данные со скриншотов.
PR приветствуются. Основной код — [MIT](LICENSE); сторонние компоненты —
[Third-party notices](THIRD_PARTY_NOTICES.md).
