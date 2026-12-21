# Отчёт: сквозной CI/CD-пайплайн

**Дата выполнения:** 21.12.2026  
**Исполнитель и группа:** указаны в [README.md](../README.md)  
**Репозиторий:** [DeepnDrag/pipeline-lab](https://github.com/DeepnDrag/pipeline-lab)  
**Задание:** [pipeline-lab-students](https://github.com/vladoky/pipeline-lab-students)

> [!NOTE]
> Отчёт содержит фактические результаты локальной работы и GitHub Actions. Преднамеренно неудачные запуски сохранены в истории для демонстрации диагностики. Реальные пароли и токены не включены.

## Содержание

- [Цель и схема](#цель-и-схема)
- [Lesson 1 — базовый пайплайн](#lesson-1--базовый-пайплайн)
- [Lesson 2 — расширенный пайплайн](#lesson-2--расширенный-пайплайн)
- [Зачётный чек-лист](#зачётный-чек-лист)
- [Вывод](#вывод)

## Цель и схема

Настроить воспроизводимую цепочку от изменения исходного кода до развёртывания конкретной версии приложения из релизного репозитория и проверить возможность отката без пересборки старого образа.

```mermaid
flowchart TD
    A["Git push / git tag"] --> B["Ruff + pytest"]
    B --> C["Docker build"]
    C --> D["Trivy"]
    D --> E["GHCR push"]
    E --> F["Smoke: health + version"]
    F --> G["Artifactory virtual / remote cache"]
    G --> H["docker-staging-local"]
    H -->|"Promotion: copy"| I["docker-release-local"]
    I --> J["Docker Compose: deploy"]
    J -->|"Rollback: explicit tag"| I
```

Promotion и локальный деплой выполнялись после успешной проверки CI; эти операции в данной работе запускались вручную командами, а не автоматически из GitHub Actions.

| Компонент | Назначение |
|---|---|
| Flask, Python | HTTP API приложения |
| Ruff, pytest | Статическая проверка и unit-тесты |
| GitHub Actions | Оркестрация CI |
| Docker / Compose | Сборка и развёртывание |
| Trivy | Сканирование образа |
| GHCR | Публикация версий |
| JFrog Container Registry / Artifactory | Remote, virtual, staging, release |
| PostgreSQL | База данных локального стенда |

---

## Lesson 1 — базовый пайплайн

### 0. Подготовка окружения

Локальный стенд запущен через Docker Compose. Контейнеры Artifactory и PostgreSQL имеют статус healthy.

| Инструмент | Версия |
|---|---|
| Docker | 26.0.0 |
| Docker Compose | v2.26.1-desktop.1 |
| Python | 3.11.8 |
| JFrog CLI | Установлен дополнительно |

```bash
docker compose ps
docker --version
docker compose version
python --version
jf c show
```

JFrog CLI первоначально отсутствовал в PATH. После установки интерактивная настройка в Git Bash завершалась ошибкой EOF. Использована неинтерактивная настройка с вводом пароля без отображения:

```bash
read -s -p "Пароль Artifactory: " ART_PASSWORD
echo
jf c add jcr --url=http://localhost:8082 --user=admin \
  --password="$ART_PASSWORD" --interactive=false
jf c show
jf rt ping
unset ART_PASSWORD
```

Проверка соединения вернула `OK`. CLI выводил предупреждение об устаревании парольной авторизации; для стенда соединение работало.

![Проверка локального стенда и версий](images/l1-setup.png)

*Проверка локального стенда и версий.*

### 1. Локальный запуск приложения

В каталоге app подготовлено окружение Python и установлены зависимости. Ошибка `No module named flask` устранена установкой зависимостей.

```bash
cd app
python -m pip install -r requirements-dev.txt
python -m flask --app app run --port 8000 &
curl localhost:8000
curl localhost:8000/health
kill %1
```

Оба HTTP-запроса завершились кодом 200:

```json
{"service":"demo-app","version":"dev"}
{"status":"ok"}
```

![Локальный запуск Flask и HTTP-проверки](images/l1-flask.png)

*Локальный запуск Flask и HTTP-проверки.*

### 2. Линтер и тесты

Выполнены локальные проверки:

```bash
ruff check .
pytest tests -v
```

- Ruff: All checks passed.
- Pytest: 3 passed in 0.22s.
- Проверены HTTP 200 на корневом маршруте, наличие версии и healthcheck.

В CI настроена установка Python 3.12 и dev-зависимостей, затем Ruff и pytest. В удалённом запуске все три теста прошли за 0,15 с.

![Локальная проверка Ruff и pytest](images/l1-local-tests.png)

*Локальная проверка Ruff и pytest.*
![Успешные тесты в GitHub Actions](images/l1-ci-tests.webp)

*Успешные тесты в GitHub Actions.*

### 3. Сборка Docker-образа

В CI добавлена job docker, зависящая от lint-test. При сборке передаётся `APP_VERSION` из SHA коммита, чтобы развёрнутая версия была проверяемой.

Первый успешный запуск сборки занял 50 с.

![Успешные запуски проверки и сборки](images/l1-build.webp)

*Успешные запуски проверки и сборки.*

### 4. Сканирование безопасности

Добавлен шаг Trivy с ненулевым кодом выхода при обнаружении уязвимостей, соответствующих порогу. Первоначальный базовый образ вызвал отказ сканирования. После обновления базового образа до Python 3.12 slim проверка CRITICAL прошла.

![Первоначальный отказ Trivy](images/l1-trivy-fail.webp)

*Первоначальный отказ Trivy.*
![Повторное сканирование после обновления образа](images/l1-trivy-pass.webp)

*Повторное сканирование после обновления образа.*

### 5. Публикация в GHCR

Настроены права `contents: read`, `packages: write` и авторизация через `secrets.GITHUB_TOKEN`. Опубликован публичный контейнер `ghcr.io/deepndrag/pipeline-lab` с тегом latest и тегом SHA коммита.

```bash
docker pull ghcr.io/deepndrag/pipeline-lab:latest
```

![Публичный образ и теги в GitHub Packages](images/l1-ghcr.webp)

*Публичный образ и теги в GitHub Packages.*

### 6. Artifactory как прокси и кэш

Созданы Docker Remote `docker-ghcr` (источник GHCR) и Virtual `docker`. В Git Bash авторизация Docker выполнена через `winpty docker login localhost:8081` после ошибки интерактивного входа без TTY.

```bash
docker pull localhost:8081/docker/deepndrag/pipeline-lab:latest
```

Образ скачан, слои проверены; в интерфейсе Artifactory появился кэш `docker-ghcr-cache/deepndrag/pipeline-lab/latest`.

![Скачивание образа через virtual](images/l1-pull.webp)

*Скачивание образа через virtual.*
![Закэшированный образ в Artifactory](images/l1-cache.webp)

*Закэшированный образ в Artifactory.*

### 7. Развёртывание из Artifactory

Первоначальный файл `docker-compose.deploy.yml`:

```yaml
services:
  app:
    image: localhost:8081/docker/deepndrag/pipeline-lab:latest
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

```bash
docker compose -f docker-compose.deploy.yml up -d
curl -s localhost:8080/health
curl -s localhost:8080
docker compose -f docker-compose.deploy.yml ps
git log -1 --format=%H
```

Healthcheck вернул ok; версия приложения совпала с SHA коммита:

```text
65cda77e22e5e1f095ad5d12bc2af40f16f60d25
```

![Рабочий контейнер, healthcheck и совпадение версии](images/l1-deploy.png)

*Рабочий контейнер, healthcheck и совпадение версии.*

---

## Lesson 2 — расширенный пайплайн

### 01. Кэширование зависимостей и слоёв

Для Python включён pip cache, для Docker — GitHub Actions cache:

```yaml
# setup-python
cache: pip
cache-dependency-path: app/requirements-dev.txt

# docker/build-push-action
cache-from: type=gha
cache-to: type=gha,mode=max
```

Сборка с `load: true` позволяет проверить локальный образ Trivy, затем `push: true` публикует образ; кэш используется повторно.

| Метрика | Первый запуск №7 | Повторный запуск №8 | Сокращение |
|---|---:|---:|---:|
| lint-test | 11 с | 9 с | 18,2% |
| docker | 59 с | 45 с | 23,7% |
| Полный CI | 84 с | 67 с | 20,2% |

Разница измерена на двух запусках и зависит также от нагрузки runner.

![Первый запуск с кэшированием](images/l2-cache-cold.webp)

*Первый запуск с кэшированием.*
![Повторный запуск с прогретым кэшем](images/l2-cache-warm.webp)

*Повторный запуск с прогретым кэшем.*

### 02. Версионирование

Workflow запускается на main и тегах v*. Метаданные образа формирует docker/metadata-action:

```yaml
on:
  push:
    branches: [main]
    tags: ['v*']
# docker/metadata-action:
flavor: |
  latest=false
tags: |
  type=sha,format=long
  type=semver,pattern={{version}}
  type=raw,value=latest,enable={{is_default_branch}}
```

Для ветки APP_VERSION равен SHA, для релизного тега — семантической версии. Создан тег v0.1.0, опубликован образ 0.1.0, latest остался связан с main.

```bash
git tag v0.1.0
git push origin v0.1.0
docker pull localhost:8081/docker/deepndrag/pipeline-lab:0.1.0
```

Развёртывание подтвердило `{"service":"demo-app","version":"0.1.0"}`.

![Семантические теги в GHCR](images/l2-semver.webp)

*Семантические теги в GHCR.*
![Проверка версии 0.1.0](images/l2-semver-deploy.png)

*Проверка версии 0.1.0.*

### 03. Trivy и политика исключений

Порог проверки расширен до HIGH и CRITICAL. До фильтрации Trivy обнаружил 51 HIGH и 0 CRITICAL в Debian 13.8. Многие записи относились к системным библиотекам и не имели доступной исправленной версии. CI завершился ошибкой.

```yaml
severity: CRITICAL,HIGH
ignore-unfixed: true
exit-code: "1"
```

После фильтрации уязвимостей без доступного исправления отчёт показал 0 находок по выбранным критериям для ОС и перечисленных Python-пакетов. Это **не означает**, что ранее обнаруженные 51 уязвимость исправлены или образ абсолютно безопасен.

Файл .trivyignore содержит обоснование отсутствия индивидуальных исключений:

```text
# Индивидуальные исключения отсутствуют.
# Уязвимости без доступного исправления фильтруются ignore-unfixed.
# При появлении исправлений они снова будут учитываться сканером.
```

![51 HIGH, 0 CRITICAL до фильтрации](images/l2-trivy-51.webp)

*51 HIGH, 0 CRITICAL до фильтрации.*
![Успешный запуск после ignore-unfixed](images/l2-trivy-pass.webp)

*Успешный запуск после ignore-unfixed.*

### 04. Диагностика сломанного workflow

Скопирован учебный шаблон templates/ci-broken.yml в .github/workflows/broken.yml. Ошибки воспроизведены и устранены последовательно.

| № | Диагностика | Исправление |
|---|---|---|
| 1 | Invalid workflow file, YAML syntax | Исправлен отступ шага Ruff |
| 2 | repository name must be lowercase | Имя изменено на ghcr.io/deepndrag/demo-app |
| 3 | failed to fetch anonymous token, HTTP 403 | Добавлен docker/login-action с GITHUB_TOKEN |

![Ошибка YAML](images/l2-broken-yaml.webp)

*Ошибка YAML.*
![Ошибка регистра имени](images/l2-broken-name.webp)

*Ошибка регистра имени.*
![Ошибка авторизации GHCR](images/l2-broken-auth.webp)

*Ошибка авторизации GHCR.*
![Исправленный broken.yml: Success, 54 с](images/l2-broken-fixed.webp)

*Исправленный broken.yml: Success, 54 с.*

После успешного запуска временный workflow удалён:

```bash
git rm .github/workflows/broken.yml
git commit -m "chore: remove fixed debug workflow"
git push
```

### 05. Smoke test

Добавлена job smoke после docker. Она скачивает опубликованный SHA-тег, поднимает контейнер, проверяет /health и сравнивает фактическую версию с ожидаемой (SHA на main, semver на теге). При ошибке выводятся логи, контейнер удаляется независимо от результата.

```yaml
smoke:
  needs: docker
  runs-on: ubuntu-latest
  steps:
    - name: Login to GHCR
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    - name: Pull image
      run: docker pull ghcr.io/deepndrag/pipeline-lab:sha-${{ github.sha }}
    - name: Run container
      run: |
        docker run -d --name smoke-app -p 8000:8000 \
          ghcr.io/deepndrag/pipeline-lab:sha-${{ github.sha }}
    - name: Health check
      run: |
        curl -fsS --retry 10 --retry-all-errors \
          --retry-delay 2 --max-time 5 http://localhost:8000/health
        echo
    - name: Check version
      run: |
        EXPECTED="$GITHUB_SHA"
        if [[ "$GITHUB_REF_TYPE" == "tag" ]]; then
          EXPECTED="${GITHUB_REF_NAME#v}"
        fi
        ACTUAL=$(curl -fsS http://localhost:8000/ | jq -r '.version')
        echo "Expected: $EXPECTED"
        echo "Actual:   $ACTUAL"
        test "$ACTUAL" = "$EXPECTED"
    - name: Container logs
      if: failure()
      run: docker logs smoke-app
    - name: Cleanup
      if: always()
      run: docker rm -f smoke-app || true
```

В первом запуске запрос завершился с curl 56 (Connection reset by peer). Повторные запросы с --retry-all-errors позволили дождаться запуска сервиса.

Для отрицательного теста временно добавлен возврат HTTP 500 при APP_VERSION, отличной от dev. Unit-тесты прошли, а smoke закономерно упал с кодом curl 22. После git revert восстановлена исходная функция.

| Запуск | Состояние |
|---|---|
| №19 | Ошибка запуска smoke |
| №20 | Все job успешно, SHA совпал |
| №21 | Преднамеренный HTTP 500, failure |
| №22 | Revert, три зелёных job |

![Исходная ошибка подключения](images/l2-smoke-startup.webp)

*Исходная ошибка подключения.*
![Healthcheck и совпадение версии](images/l2-smoke-ok.webp)

*Healthcheck и совпадение версии.*
![Отрицательный тест HTTP 500](images/l2-smoke-500.webp)

*Отрицательный тест HTTP 500.*
![Успешный CI после восстановления](images/l2-smoke-revert.webp)

*Успешный CI после восстановления.*

### 06. Promotion

Созданы локальные Docker-репозитории docker-staging-local и docker-release-local. Версия 0.1.0 загружена через virtual, затем помещена в staging и скопирована в release:

```bash
docker pull localhost:8081/docker/deepndrag/pipeline-lab:0.1.0
docker tag localhost:8081/docker/deepndrag/pipeline-lab:0.1.0 \
  localhost:8081/docker-staging-local/pipeline-lab:0.1.0
docker push localhost:8081/docker-staging-local/pipeline-lab:0.1.0
jf rt docker-promote --server-id=jcr --source-tag=0.1.0 --copy=true \
  pipeline-lab docker-staging-local docker-release-local
docker pull localhost:8081/docker-release-local/pipeline-lab:0.1.0
```

Digest при push в staging и pull из release совпал:

```text
sha256:75beed55eac7be1994c71f21f116801260c3829cded7de9f19990c099c83bc25
```

Образ не пересобирался при продвижении. Сохранение неизменного манифеста позволяет переносить тот же артефакт из staging в release.

![Создание локальных репозиториев](images/l2-repos.webp)

*Создание локальных репозиториев.*
![Публикация в staging](images/l2-staging-push.png)

*Публикация в staging.*
![Скачивание из release с тем же digest](images/l2-release-pull.png)

*Скачивание из release с тем же digest.*
![Версия 0.1.0 в staging и release](images/l2-release-tree.webp)

*Версия 0.1.0 в staging и release.*
![Развёртывание релизного образа](images/l2-release-deploy.png)

*Развёртывание релизного образа.*

### 07. Rollback

В приложение добавлено видимое поле message="v2". Выпущен тег v0.2.0, CI №25 успешно завершился. Образ 0.2.0 продвинут тем же способом в release.

```bash
git tag v0.2.0
git push origin v0.2.0
# После успешного CI: pull, tag, push и docker-promote.
# Обновление:
sed -i 's|pipeline-lab:0.1.0|pipeline-lab:0.2.0|' docker-compose.deploy.yml
docker compose -f docker-compose.deploy.yml up -d
# Откат:
sed -i 's|pipeline-lab:0.2.0|pipeline-lab:0.1.0|' docker-compose.deploy.yml
docker compose -f docker-compose.deploy.yml up -d
```

| Операция | Фактическая версия | Время real |
|---|---|---:|
| Обновление | 0.2.0 | 13,618 с |
| Откат | 0.1.0 | 13,384 с |

После обновления появилось поле message, после отката оно исчезло. Оба healthcheck вернули ok. В выводе были кратковременные ошибки соединения во время старта, итоговый ответ приложения корректен. Старый образ остался в release.

![CI для v0.2.0](images/l2-rollback-tag.webp)

*CI для v0.2.0.*
![Promotion 0.2.0](images/l2-rollback-promote.png)

*Promotion 0.2.0.*
![Обновление с замером времени](images/l2-upgrade-time.png)

*Обновление с замером времени.*
![Откат с замером времени](images/l2-rollback-time.png)

*Откат с замером времени.*
![Оба релизных образа сохранены](images/l2-rollback-tree.webp)

*Оба релизных образа сохранены.*

### 08. Полный цикл с нуля (зачётное)

Выпущен релиз v1.0.0, CI №27 успешен. На основе готового образа произведён Promotion через staging, затем локально выполнено развёртывание из release.

![Зелёный CI для v1.0.0](images/l2-full-100-tag.webp)

*Зелёный CI для v1.0.0.*
![Promotion 1.0.0](images/l2-full-100-promote.png)

*Promotion 1.0.0.*
![Версия 1.0.0, healthcheck ok, контейнер Up](images/l2-full-100-deploy.png)

*Версия 1.0.0, healthcheck ok, контейнер Up.*

Следом внесено изменение message="patch 1.0.1", создан тег v1.0.1. CI №29 на main и №30 на теге успешны. Версия 1.0.1 прошла тот же путь без ручного docker build.

![Зелёный CI для v1.0.1](images/l2-full-101-tag.webp)

*Зелёный CI для v1.0.1.*
![Promotion 1.0.1](images/l2-full-101-promote.webp)

*Promotion 1.0.1.*
![Развёрнутый патч 1.0.1](images/l2-full-101-deploy.png)

*Развёрнутый патч 1.0.1.*

В GHCR присутствуют latest, SHA-теги, 0.2.0, 1.0.0, 1.0.1; remote-cache Artifactory содержит также 0.1.0. В финальном состоянии развёрнут 1.0.0 после отката, а 1.0.1 остаётся доступным в хранилище.

![Теги GHCR](images/l2-full-ghcr.webp)

*Теги GHCR.*
![Кэш Artifactory с версиями](images/l2-full-cache.webp)

*Кэш Artifactory с версиями.*

Для повторения продвижения конкретного релиза:

```bash
VERSION=1.0.1
docker pull "localhost:8081/docker/deepndrag/pipeline-lab:$VERSION"
docker tag "localhost:8081/docker/deepndrag/pipeline-lab:$VERSION" \
  "localhost:8081/docker-staging-local/pipeline-lab:$VERSION"
docker push "localhost:8081/docker-staging-local/pipeline-lab:$VERSION"
jf rt docker-promote --server-id=jcr --source-tag="$VERSION" --copy=true \
  pipeline-lab docker-staging-local docker-release-local
docker pull "localhost:8081/docker-release-local/pipeline-lab:$VERSION"
```

## Зачётный чек-лист

По одному скриншоту на каждый из пяти пунктов задания 08.

#### 1. Нет сломанных или лишних workflow

- [x] В Git отслеживается только .github/workflows/ci.yml; broken.yml удалён.

![Чек-лист 1 — git ls-files .github/workflows](images/l2-check-01-workflows.png)

*Чек-лист 1 — git ls-files .github/workflows.*

#### 2. .trivyignore с осмысленным комментарием

- [x] Описана политика исключений; индивидуальные исключения не добавлялись, уязвимости без доступного исправления фильтруются настройкой ignore-unfixed.

![Чек-лист 2 — содержимое .trivyignore](images/l2-check-02-trivyignore.png)

*Чек-лист 2 — содержимое .trivyignore.*

#### 3. Зелёный пайплайн по тегу и ветке

- [x] CI №29 и №31 на main, №30 на v1.0.1 завершились успешно.

![Чек-лист 3 — зелёные запуски main и v1.0.1](images/l2-check-03-ci.webp)

*Чек-лист 3 — зелёные запуски main и v1.0.1.*

#### 4. Deploy-файл смотрит в release-репозиторий Artifactory

- [x] Образ явно зафиксирован как localhost:8081/docker-release-local/pipeline-lab:1.0.0.

![Чек-лист 4 — docker-compose.deploy.yml](images/l2-check-04-deploy.png)

*Чек-лист 4 — docker-compose.deploy.yml.*

#### 5. Откат к 1.0.0 занимает меньше минуты

- [x] Обновление до 1.0.1 и откат до 1.0.0 подтверждены HTTP-ответами. Контрольный откат с проверками занял в данном измерении **13,599 с** (менее 60 с).

```bash
time (
  sed -i 's|pipeline-lab:1.0.1|pipeline-lab:1.0.0|' docker-compose.deploy.yml &&
  docker compose -f docker-compose.deploy.yml up -d &&
  curl -fsS --retry 10 --retry-all-errors --retry-delay 2 localhost:8080/health &&
  echo &&
  curl -fsS --retry 10 --retry-all-errors --retry-delay 2 localhost:8080 &&
  echo
)
```

![Чек-лист 5 — откат за 13,599 с](images/l2-check-05-rollback.png)

*Чек-лист 5 — откат за 13,599 с.*

---

## Вывод

Выполнены оба занятия: сборка, линтинг, тестирование, сканирование, публикация, кэширование, версионирование, Promotion и Rollback. Воспроизведены и исправлены три ошибки учебного workflow и проверен отказ smoke при HTTP 500. Контрольный откат до 1.0.0 занял 13,599 с без повторной сборки старого образа.

Ограничения учебной реализации: smoke выполняется после публикации в GHCR, поэтому неудачный тест блокирует дальнейшее продвижение, а не уже состоявшуюся публикацию. GHCR SHA-тег одного коммита может быть перезаписан запуском по релизному тегу; запуски выполнялись последовательно, а деплой использует явный semver из release. Фильтрация ignore-unfixed не заменяет исправление уязвимостей. Предупреждение Compose об orphan-контейнерах связано с общим именем проекта с Artifactory; контейнеры не удалялись.

[К README](../README.md) · [История запусков CI](https://github.com/DeepnDrag/pipeline-lab/actions)
