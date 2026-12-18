# Отчёт по домашнему заданию № 6. CI/CD проекта Fitness

**Студент:** Джафари Хоссаин

**Группа:** БР1.2

**Ветка:** `feat/hw6`

**Проверенный коммит:** `de5e108`

## Цель

Автоматизировать сборку, тестирование и развёртывание проекта Fitness из лабораторной работы № 4. После развёртывания проверить публичный API Gateway.

## Как устроен процесс

Конфигурация находится в файле [fitness-hw6.yml](../../../../.github/workflows/fitness-hw6.yml). Проверенный запуск начался после push в `feat/hw6`. В конфигурации также предусмотрен ручной запуск, а развёртывание разрешено только для этой ветки.

| Задание | Где выполняется | Что проверяет |
|---|---|---|
| `test` | GitHub-hosted runner, `ubuntu-latest` | `npm ci` устанавливает зависимости по lock-файлу, `npm run build` собирает проект, `npm test` запускает тесты. Для проекта используется Node.js 22. |
| `deploy` | Self-hosted Linux x64 Runner в Railway с меткой `fitness-railway` | Запускается после успешного `test`, развёртывает тот же коммит в окружении `production` и проверяет публичный API. |

Перед развёртыванием workflow проверяет доступность файла `/etc/fitness/.env` для чтения и наличие переменной `FITNESS_PUBLIC_URL`. Скрипт [deploy.sh](../../laboratory/lab4/deployment/deploy.sh) проверяет конфигурацию Docker Compose, при необходимости создаёт сеть `fitness-network`, собирает и запускает контейнеры и опрашивает локальный `/health`. Затем шаг **Verify the public API** отдельно запрашивает публичный `/health` и проверяет значения полей `status` и `service`.

## Результаты

В запуске **Fitness HW6 #1** задание `test` завершилось за 16 секунд, а `deploy` — за 3 минуты. Шаг **Deploy this commit** занял 2 минуты 51 секунду. Шаг **Verify the public API** завершился успешно. В запуске также было предупреждение об устаревшем Node.js 20 в используемых версиях GitHub Actions. Итоговый статус запуска — успешный.

### Рисунок 1. Регистрация Runner и получение задания

Снимок консоли Railway показывает регистрацию Runner и строки `Listening for Jobs` и `Running job: deploy`.

![Консоль Railway — Runner получил задание deploy](screenshots/01-runner.png)

### Рисунок 2. Успешное выполнение GitHub Actions

Снимок запуска **Fitness HW6 #1** показывает зелёные статусы `test` и `deploy`, включая шаг проверки публичного API.

![Успешные задания test и deploy в GitHub Actions](screenshots/02-actions-success.png)

### Рисунок 3. Ответ публичного API Gateway

Проверка в браузере вернула следующий ответ. [Публичный endpoint /health](https://clever-analysis-645596576fe90a67.up.railway.app/health)

```json
{"status":"ok","service":"api-gateway"}
```

![Ответ публичного API Gateway в браузере](screenshots/03-public-health.png)

## Вывод

Для коммита `de5e108` подтверждены успешные тесты, развёртывание на Railway и доступность публичного API Gateway. Скриншоты фиксируют результаты на момент проверки. Для защиты при недоступности sandbox можно показать сохранённый результат запуска, шаг **Verify the public API** и зафиксированный ответ браузера. [Запуски Fitness HW6](https://github.com/343549/ITMO-ACS-Backend-2026-A/actions/workflows/fitness-hw6.yml)
