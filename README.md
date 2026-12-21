# Сквозной CI/CD-пайплайн: от кода до развёртывания

**Выполнил:** Хисматулин Т.Д.  

[![CI](https://github.com/DeepnDrag/pipeline-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/DeepnDrag/pipeline-lab/actions/workflows/ci.yml)

Учебная работа по организации сквозного пайплайна для Flask-приложения: проверка кода, сборка Docker-образа, сканирование Trivy, публикация в GHCR, кэширование в Artifactory, Promotion и Rollback.

## Отчёт и материалы

- **[Отчёт по лабораторной работе — Lesson 1 и Lesson 2](reports/Pipeline.md)** — ход работы, команды, результаты, скриншоты и зачётный чек-лист.
- [GitHub Actions](https://github.com/DeepnDrag/pipeline-lab/actions) — история успешных и тестовых неудачных запусков.
- [GitHub Packages](https://github.com/DeepnDrag/pipeline-lab/pkgs/container/pipeline-lab) — контейнерные образы.

## Результаты

| Раздел | Результат |
|---|---|
| Lesson 1 — базовый CI/CD | 8/8 |
| Lesson 2 — расширенный пайплайн | 8/8 |
| Итоговый чек-лист | 5/5 подтверждений |
| Развёрнутая версия после контрольного отката | 1.0.0 |
| Время контрольного отката | 13,599 с |

## Структура

| Путь | Назначение |
|---|---|
| `app/` | Flask-приложение, тесты, Dockerfile |
| `.github/workflows/ci.yml` | CI: lint-test → docker → smoke |
| `.trivyignore` | Политика индивидуальных исключений |
| `docker-compose.yml` | Локальный стенд Artifactory |
| `docker-compose.deploy.yml` | Развёртывание образа из release |
| `reports/Pipeline.md` | Полный отчёт |
| `reports/images/` | Скриншоты выполнения |

## Конфиденциальность

Репозиторий открыт для проверки. В отчёте и приложенных скриншотах реальные пароли и токены не публикуются. Авторизация CI выполняется через `secrets.GITHUB_TOKEN`, локальные учётные данные хранятся вне отчёта. Перед публикацией изменений необходимо убедиться, что в файлах и истории Git нет действующих секретов; при обнаружении опубликованного секрета его следует заменить.

Исходные учебные материалы: [vladoky/pipeline-lab-students](https://github.com/vladoky/pipeline-lab-students).
