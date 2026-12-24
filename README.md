# Antigona · Core + World

[![World recordings](https://img.shields.io/badge/WORLD-RECORDINGS-65EBD0?style=for-the-badge&labelColor=162039)](https://antigona.org/#motion) [![RU](https://img.shields.io/badge/RU-%D0%97%D0%90%D0%9F%D0%98%D0%A1%D0%98-BAABFF?style=for-the-badge&labelColor=162039)](https://antigona.org/?lang=ru#motion)

[Presentation · Презентация](PRESENTATION.md) · [Checks · Проверки](CHECKS.md)

[English](https://antigona.org/) · [Русский](https://antigona.org/?lang=ru) · [Telegram @AntigonaAI_bot](https://t.me/AntigonaAI_bot)

Core handles tasks from Telegram and the terminal. A verifier checks the result. World visualizes events in a read-only 2D office.

Core принимает задачи из Telegram и терминала. Верификатор проверяет результат. World показывает события в 2D-офисе в режиме наблюдения.

| 01 · Request / Запрос | 02 · Execution / Выполнение | 03 · Verification / Проверка |
|---|---|---|
| Telegram / CLI | Agent / Агент | Verifier / Верификатор |

[Watch World recordings](https://antigona.org/#motion) · [Посмотреть записи World](https://antigona.org/?lang=ru#motion)

## Watch / Посмотреть

| Demo · Демонстрация | English | Русский |
|---|---|---|
| Project presentation · Презентация | [36 s](https://antigona.org/#video-en) | [36 с](https://antigona.org/?lang=ru#video-ru) |
| Skill validation · Проверка навыка | [CLI](https://antigona.org/#cli-demo-en) | [CLI](https://antigona.org/?lang=ru#cli-demo-ru) |
| World screen recordings · Записи World | [Gallery](https://antigona.org/#motion) | [Галерея](https://antigona.org/?lang=ru#motion) |

## 2026-12-24 · Agent Vault — access experiments / Эксперименты с доступом

Agent Vault is a separate authentication and credential-broker prototype. An Android application approves a one-time request using a device-bound signing key. The current integration experiments expose only read-only fixtures, not production data or editor access.

Agent Vault — отдельный прототип подтверждения входа и посредника для секретов. Android-приложение подтверждает одноразовый запрос ключом, привязанным к устройству. В текущих интеграционных экспериментах доступно только чтение тестовых данных; рабочие данные и редактирование не подключены.

| Service / Сервис | Confirmed in isolated TEST / Подтверждено в TEST |
|---|---|
| World | Physical Android login and test agent list / Вход с телефона и список тестовых агентов |
| n8n | Physical Android login and read-only workflow list / Вход с телефона и список воркфлоу для чтения |
| Hermes | Physical Android login and read-only session list / Вход с телефона и список сессий для чтения |

15 automated checks passed across the three test backends. Physical Android read-only TEST login was confirmed for all three services. Native application login, editor access and production rollout are not claimed.

15 автоматических проверок прошли на трёх тестовых сервисах. На физическом Android подтверждён тестовый вход для чтения во все три сервиса. Собственный вход приложений, доступ к редактированию и рабочий запуск не заявлены.

[Detailed verification scope / Границы проверки](CHECKS.md#agent-vault-test--2026-12-24)

## 2026-12-23 · Updates / Обновления

- The public home page now has screen recordings and screenshots of World, CLI, n8n and Telegram. The dated World tour is 42 seconds.
- На главной странице появились записи экрана и скриншоты World, CLI, n8n и Telegram. Обзор World от 23 декабря длится 42 секунды.
- The test results on the home page are attached to the indicated revisions; they do not establish production release readiness.
- Результаты тестов на главной относятся к указанным версиям и не означают готовность рабочего релиза.

## 2026-12-22 · Earlier updates / Предыдущие обновления

- World now has a three-step simulation with pause and manual navigation. It uses illustrative events.
- На сайте появилась симуляция World с паузой и переключением трёх этапов. События демонстрационные.
- Telegram links now point to @AntigonaAI_bot. Ссылки Telegram обновлены в обеих языковых версиях.

[Checks and evidence · Проверки и подтверждения](CHECKS.md)

Public documentation only. Исходный код Core и World остаётся закрытым.
