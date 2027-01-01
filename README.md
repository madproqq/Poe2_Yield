# Poe2_Yield

**Know what your farming is worth.**  
**Узнайте, сколько приносит ваш фарм.**

Free Windows x64 companion for Path of Exile 2 · Public beta 0.1.1

[English](#english) · [Русский](#русский)

## English

Poe2_Yield is a lightweight tool for tracking farming results and estimating the value of your stash in Path of Exile 2. It helps you compare farming sessions and understand how much currency you earn without manually keeping a spreadsheet.

### Features

- **Farm tracker:** track loot, run duration, session history and estimated Divine Orbs per hour.
- **Stash valuation:** estimate the value of recognized items using market prices; supported special tabs can be scanned.
- **Capture modes:** manual capture is recommended. Optional automatic farm and special-tab stash captures require an informed choice at each launch (see the warning below).
- **Interface:** Russian and English, in-app language switching, and a compact farming overlay.
- **No subscription:** all features are free; no game-account sign-in or separate Python installation is needed.

Estimates are not guaranteed market prices. Recognition errors and incomplete scans are possible in this early beta; check important results yourself.

### Download and installation

1. Open the repository's **Releases** section and download `Poe2_Yield_v0.1.1_windows_x64.zip`.
2. Compare the ZIP's SHA-256 with the checksum provided for the release.
3. Extract the entire archive to a folder you control. Keep the runtime directory next to `Poe2_Yield.exe`.
4. Launch `Poe2_Yield.exe`. Choose your language and capture settings.

From 0.1.1 onward, the app checks for future versions through the permanent numeric repository ID in the official GitHub Releases API at startup when idle. This prevents a GitHub username change from interrupting updates. Click **Update** to download and verify the archive (GitHub SHA-256 digests and the release manifest). Click **Restart** after finishing your map and analysis. No account sign-in or private credentials are needed. The previous runtime, settings and farming history are retained. You can also download ZIPs manually from Releases. If you are still on 0.1 and the GitHub account has already been renamed, download 0.1.1 manually from this repository's Releases.

### Important: game rules and capture modes

> [Grinding Gear Games' third-party application policy](https://www.pathofexile.com/developer/docs#policy) limits reading the screen or clipboard to a single read per manual key press. Automatic screen capture falls outside this rule. Using such a mode may result in sanctions, including account termination. **Manual capture is recommended.**

At every launch, the application displays a warning before automatic capture is allowed. Declining or closing it leaves automatic capture off. If the warning cannot be displayed, automatic capture stays unavailable until restart. After the warning, the user can explicitly change the capture setting. Automatic special-tab stash scanning works only while the PoE 2 window is active and no map is active; it can be disabled in the stash tab. A manual capture or import pauses automatic stash scanning until explicitly re-enabled.

The application does not send input to the game, access process memory, inject code or bypass protections. This does not make automatic screen reading compliant with GGG's rules.

### Privacy and feedback

Optional technical diagnostics require separate, explicit first-use consent and can be disabled in Settings. If enabled, the app sends only the recognition diagnostic format version (0.1.0 for both 0.1 and this updater-only bridge), a fixed diagnostic code, farm/stash scope and aggregate recognition counts to the project's Cloudflare receiver. No screenshots, account or character names, file paths, identifiers, item names, prices or free text are included. Cloudflare processes connection metadata; the app and receiver do not record IP addresses in diagnostic reports. Database records are retained for up to 14 UTC calendar days, plus up to 7 additional days in provider backups. Daily anonymous aggregates are sent to a private project repository and may be retained there for analysis.

Report bugs or suggestions through **GitHub Issues**. Include the app version, language, resolution, reproduction steps, and expected and observed behavior. Review all attachments before sharing. Do not include credentials, private messages, account details or other people's information. Manual feedback and automatic diagnostics are independent of screen-capture consent.

### Credits and support

- Project initiator and testing: **madpro**
- Development: **AI assistant (OpenAI)**

The app is free. [Voluntarily support the project on Boosty](https://boosty.to/madpro/donate). Donations are optional and do not unlock features, access or in-game items.

## Русский

Poe2_Yield — небольшой независимый помощник для учёта результатов фарма и оценки склада в Path of Exile 2. Он позволяет сравнивать игровые сессии и понимать, сколько валюты приносит фарм, без ручного ведения таблиц.

### Возможности

- **Счётчик фарма:** добыча, длительность забегов, история и ориентировочный доход в божественных сферах за час.
- **Оценка склада:** ориентировочная стоимость распознанных предметов по рыночным ценам, сканирование поддерживаемых специальных вкладок.
- **Режимы снимков:** рекомендуемый ручной режим и дополнительные автоматические снимки фарма и склада после осознанного выбора при каждом запуске.
- **Интерфейс:** русский и английский языки, переключение внутри программы, компактный оверлей фарма.
- **Бесплатно:** все функции доступны без подписки, входа в игровой аккаунт и отдельной установки Python.

Это первая бета. Цены являются оценкой; возможны ошибки распознавания и неполные результаты. Важные значения следует проверять самостоятельно.

### Установка

1. Откройте раздел **Releases** и скачайте `Poe2_Yield_v0.1.1_windows_x64.zip`.
2. Сверьте SHA-256 архива с контрольной суммой, указанной в релизе.
3. Распакуйте архив целиком в удобную папку. Не отделяйте `Poe2_Yield.exe` от каталога runtime.
4. Запустите приложение, выберите язык и настройте режим снимков.

Начиная с 0.1.1, программа проверяет новые версии через постоянный числовой идентификатор репозитория в официальном GitHub Releases при запуске, если нет активного фарма или анализа. Это позволяет сохранять обновления при смене имени владельца GitHub. Нажмите **«Обновить»** для скачивания и проверки архива по SHA-256 и манифесту GitHub, затем **«Перезапустить»** после завершения карты и анализа. Старый комплект программы, настройки и история фарма сохраняются. Также можно скачивать ZIP вручную из Releases. Если у вас ещё 0.1, а аккаунт уже переименован, скачайте 0.1.1 вручную из Releases этого репозитория.

### Важно: правила игры и режимы снимков

> [Правила сторонних приложений GGG](https://www.pathofexile.com/developer/docs#policy) разрешают читать экран или буфер обмена только один раз на ручное нажатие клавиши. Автоматический захват выходит за рамки этого правила и может привести к санкциям, вплоть до блокировки аккаунта. **Рекомендуем ручной режим.**

При каждом запуске приложение показывает предупреждение до разрешения автоматического захвата. Отказ или закрытие окна оставляет автозахват выключенным. Если предупреждение не удалось показать, автоматический захват остаётся недоступным до перезапуска. После показанного предупреждения режим можно изменить явной отметкой в настройках. Автосканирование специальных вкладок склада работает только в активном окне PoE 2 вне карты; его можно отключить во вкладке склада. Ручной снимок или импорт приостанавливает сканирование до нового явного включения.

Программа не нажимает клавиши за игрока, не читает память процесса игры, не внедряет код и не обходит защиту. Это не означает, что автоматическое чтение экрана соответствует правилам GGG.

### Конфиденциальность и обратная связь

Добровольная техническая диагностика требует отдельного явного согласия при первом использовании и отключается в настройках. При включении в Cloudflare передаются только версия формата диагностики распознавания (0.1.0 для 0.1 и переходного обновления автообновления 0.1.1), фиксированный код ошибки, раздел (фарм или склад) и общие числовые показатели распознавания. Снимки экрана, имена аккаунтов и персонажей, пути к файлам, идентификаторы, названия предметов, цены и произвольные тексты не отправляются. Cloudflare обрабатывает сетевые данные соединения; приложение и приёмник не записывают IP-адреса в диагностические отчёты. Записи в базе хранятся до 14 календарных дней UTC, резервные копии провайдера — до 7 дополнительных дней. Ежедневные обезличенные сводки передаются в закрытый репозиторий проекта и могут храниться там для анализа.

Оставляйте предложения и сообщения об ошибках в **GitHub Issues**. Укажите версию, язык, разрешение экрана, шаги воспроизведения, ожидаемый и фактический результат. Перед отправкой проверяйте вложения; не публикуйте пароли, ключи, личную переписку или данные игроков. Согласие на снимки не является согласием на отправку снимков.

### Разработка и поддержка

- Инициатор проекта и тестирование: **madpro**
- Разработка: **ИИ помощник (OpenAI)**

Программа бесплатна. [Поддержать проект добровольно на Boosty](https://boosty.to/madpro/donate). Пожертвования не обязательны и не дают дополнительных функций, доступа или игровых предметов.

---

## Distribution and license / Распространение и лицензии

The public repository distributes documentation and the compiled application, not its proprietary source code. Free use does not authorize selling, redistributing under another name or reusing proprietary code. Third-party components remain governed by their own licenses; see `THIRD_PARTY_NOTICES.txt` and `THIRD_PARTY_LICENSES/` in the package. Rights granted by those licenses, including replacing or modifying compatible separate LGPL components and debugging those modifications, are not restricted.

В публичном репозитории размещаются документация и скомпилированное приложение; собственный исходный код проекта закрыт. Бесплатное использование не даёт права продавать программу, распространять её под чужим именем или заимствовать закрытый код. Лицензии сторонних компонентов и предоставляемые ими права сохраняются, в том числе право заменять и модифицировать совместимые отдельные LGPL-компоненты и отлаживать такие изменения.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.  
Проект не связан с Grinding Gear Games и не одобрен компанией.

