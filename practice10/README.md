# Практическая работа № 10

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.
Публикация образа выполняется только из `main`. В Pull Request выполняются проверки без push.

- health endpoint: `/health`;
- образ: `ghcr.io/ba0baber/devops-ci-app`;
- основной workflow общего репозитория: `../.github/workflows/practice10.yml`.
