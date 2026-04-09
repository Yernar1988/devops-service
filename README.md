# 🧩 Skillbox App — Service Repository

Репозиторий приложения для итогового проекта **Skillbox DevOps**.

## 🛠 Стек

| Категория | Инструмент |
|-----------|-----------|
| Язык | Java (Spring Boot) |
| Контейнер | Docker |
| Реестр | Docker Hub |
| CI/CD | GitLab CI |

## 🔄 CI/CD Pipeline

\`\`\`
build → test → deploy-uat → deploy-prod (manual)
\`\`\`

- **build** — сборка Docker образа, пуш в Docker Hub (`yernar1988/skillbox-app`)
- **test** — запуск тестов
- **deploy-uat** — автодеплой на UAT
- **deploy-prod** — ручной деплой на PROD (только из master)

## 🐳 Docker

\`\`\`bash
docker pull yernar1988/skillbox-app:1.0.0
docker run -p 8080:8080 yernar1988/skillbox-app:1.0.0
\`\`\`

## 🔗 Связанные репозитории

- Инфраструктура: [devops-infra](https://github.com/Yernar1988/devops-infra)
