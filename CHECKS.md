# Agent Vault TEST · 2026-12-24

The separate access prototype was tested on isolated copies with synthetic data. These are engineering checks, not production release acceptance. / Отдельный прототип входа проверен на изолированных копиях с синтетическими данными. Это инженерные проверки, а не приёмка рабочего релиза.

| Evidence / Доказательство | Result / Результат | Scope / Границы |
|---|---|---|
| World phone login / Вход с телефона | PASS | Physical Android, browser session created, two fixture agents displayed / Физический Android, создана браузерная сессия, видны два тестовых агента |
| Three backends / Три сервиса | 15 PASS | Local automated checks, actual isolated World, n8n and Hermes backends / Локальные автоматические проверки на изолированных серверных копиях |
| n8n HTTPS | PASS | Local software signing key, two inactive fixture workflows, read-only / Локальная программная подпись, два неактивных воркфлоу, только чтение |
| Hermes HTTPS | PASS | Local software signing key, two fixture sessions, read-only / Локальная программная подпись, две тестовые сессии, только чтение |
| n8n phone / Телефон | PASS | Physical Android approval and browser session; HTML and JSON show two inactive fixture workflows / Подтверждение на Android и браузерная сессия; в HTML и JSON видны два неактивных тестовых воркфлоу |
| Hermes phone / Телефон | PASS | Physical Android approval and browser session; two completed synthetic Dashboard sessions displayed / Подтверждение на Android и браузерная сессия; видны две завершённые синтетические сессии Dashboard |
| Native application login and production rollout / Собственный вход и рабочий запуск | NOT CHECKED | No native editor, auth-provider installation, production login or write access claimed / Собственный редактор, установка провайдера авторизации, рабочий вход и доступ на изменение не заявлены |

Cross-service session and challenge reuse, unrelated browser session and prohibited write paths were rejected in tested scenarios. n8n 3.5.6 was tested in isolation; its production deployment was not tested. No new CI result is asserted.

В проверенных сценариях отклонены повторное использование сессий и запросов между сервисами, чужая браузерная сессия и запрещённая запись. n8n 3.5.6 проверен изолированно; рабочая установка не проверялась. Новый результат CI не заявлен.

---

# Public homepage navigation · 2026-12-23 / Навигация публичной главной

[EN](https://antigona.org/) · [RU](https://antigona.org/?lang=ru)

- Chromium opened both language versions. The current gallery contains World, CLI, n8n and Telegram sections, and five video elements were present. In RU, choosing «Смотреть CLI» selected the CLI gallery. The active gallery anchor is `#motion`.
- Chromium открыл обе языковые версии. В текущей галерее есть World, CLI, n8n и Telegram, на странице пять видеоэлементов. Кнопка «Смотреть CLI» переключила галерею на CLI. Действующий адрес галереи — `#motion`.
- The earlier `#atlas` demo links were outdated; documentation now points to the current gallery. These navigation observations do not verify playback, live bot delivery, physical-phone behavior, or release acceptance.
- Прежние ссылки на демонстрацию `#atlas` устарели; документация ведёт в текущую галерею. Сверка навигации не доказывает воспроизведение видео, доставку ответа ботом, работу на физическом телефоне или готовность релиза.

---

Historical evidence below concerns the previous page version. / Ниже исторические результаты для предыдущей версии страницы.

# World · 12 s · 2026-12-22

[EN](https://antigona.org/#motion) · [RU](https://antigona.org/?lang=ru#motion)

Chromium played the new simulation on the public site. The third slide showed the localized verification step. The previous simulation advanced to step two.

Chromium запустил новую симуляцию на сайте. Третий слайд показал этап проверки на выбранном языке. В прежней симуляции сработал переход на второй шаг.

| Language / Язык | Viewport / Экран | Page / Страница | Telegram | Videos / Видео |
|---|---:|---:|---:|---:|
| RU | 390 px | 390 px | 4 | 5 |
| EN | 1360 px | 1360 px | 4 | 5 |

## Repeat run · Повторная проверка · 2026-12-22

- **RU → EN → RU** — Chromium, 390 px. The language switch kept `#motion` on both transitions. При смене языка дважды сохранился раздел симуляции.
- **Video / Видео** — Chromium played the 12 s simulation. FFmpeg decoded all five embedded videos to the last frame without errors. Браузер воспроизвёл новую симуляцию. FFmpeg полностью декодировал два вступительных видео по 864 кадра, два ролика CLI по 432 кадра и симуляцию из 216 кадров.
- **Links / Ссылки** — [Telegram](https://t.me/AntigonaAI_bot) displayed the Antigona bot and its start button. [GitHub](https://github.com/drugmeups051-sketch/antigona-public) opened publicly. Telegram показал карточку и кнопку запуска бота. Публичный репозиторий открылся без входа.
- **Load / Загрузка** — The first EN navigation exceeded the 5.5 s test timeout. The repeat run loaded RU in 4.3 s and EN in 6.7 s with a 30 s timeout. При первом запуске английская страница не уложилась в лимит 5,5 с. Повторный запуск с лимитом 30 с занял 4,3 с для RU и 6,7 с для EN.

These are individual browser runs on simulated screens. No bot message was sent. Отдельные прогоны на эмулированных экранах. Ответ бота и работа на физическом телефоне не проверялись.

## Earlier check / Предыдущая проверка

# 2026-12-22 · Chromium

[Public page](https://antigona.org/) · [Страница на русском](https://antigona.org/?lang=ru)

The browser test opened the public site with reduced motion, checked four Telegram links and four videos per locale, pressed Next and compared page width with viewport width.

Браузер открыл сайт с ограничением анимации, проверил четыре ссылки Telegram и четыре элемента видео в каждой версии, нажал «Далее» и сверил ширину страницы с экраном.

## Browser output / Вывод проверки

> 390 СИМУЛЯЦИЯ 02 / 03 · Агент выполняет задачу. 390
> 1360 SIMULATION 02 / 03 · The agent runs the task. 1360
> PASS

Scope excludes bot replies, video playback and release acceptance. Ответ бота, воспроизведение видео и готовность релиза не проверялись.
