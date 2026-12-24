# Antigona · A task in three scenes / Задача в трёх сценах

[World screen recordings](https://antigona.org/#motion) · [Записи экрана World](https://antigona.org/?lang=ru#motion)

## 01 · Request / Запрос

An operator asks the agent to check a skill card. Opening the Telegram bot does not grant operator access.

Оператор просит проверить карточку навыка. Переход в Telegram сам по себе не даёт прав оператора.

---

## 02 · Execution / Выполнение

Core runs the check. The CLI recording shows a standalone validation on a clean installation.

Core запускает проверку. В записи терминала показана отдельная проверка на чистой установке.

[Watch CLI](https://antigona.org/#cli-demo-en) · [Смотреть CLI](https://antigona.org/?lang=ru#cli-demo-ru)

---

## 03 · Verification / Проверка результата

The verifier decides whether to close the task. World displays events without controlling agents. The 22 December website simulation illustrated the process using simulated events; the current gallery contains screen recordings and screenshots.

Верификатор решает, можно ли закрыть задачу. World показывает события без управления агентами. Симуляция сайта от 22 декабря показывала процесс на демонстрационных событиях; текущая галерея содержит записи и скриншоты.

[Browser test scope and results / Что проверили в браузере](CHECKS.md)

---

## Access layer · Agent Vault / Уровень доступа

A separate prototype pairs a browser request with approval from an Android device. It verifies the signature before creating the test viewer session. World, n8n and Hermes expose isolated fixture data only; modification, other sessions and credential routes are blocked in the tested scenarios.

Отдельный прототип связывает запрос браузера с подтверждением на Android-устройстве. После проверки цифровой подписи создаётся тестовая сессия просмотра. World, n8n и Hermes отдают только изолированные тестовые данные; изменение, чужие сессии и маршруты секретов в проверенных сценариях закрыты.

[Verification scope / Границы проверки](CHECKS.md#agent-vault-test--2026-12-24). Physical Android approval and read-only TEST browser access are confirmed for all three services. No native application login, editor access or production rollout is claimed. Для всех трёх сервисов подтверждены Android-подпись и тестовый вход для чтения. Собственный вход приложений, редактирование и рабочий запуск не заявлены.
