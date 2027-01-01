# YayaBank

[![account-service CI](https://github.com/mohamedhenyaya/yayabank/actions/workflows/account-service-ci.yml/badge.svg)](https://github.com/mohamedhenyaya/yayabank/actions/workflows/account-service-ci.yml)

Application bancaire fullstack en microservices, avec une chaîne CI/CD complète,
du commit au déploiement sur AWS.

> Projet de démonstration : toutes les données sont fictives.

**Statut : en cours de développement.** Le socle du service Compte, son image Docker
et sa CI sont en place. Prochaines étapes : analyse de qualité, puis gestion des comptes.

## Lancer le service Compte

Prérequis : Java 25 et Docker.

```bash
git clone https://github.com/mohamedhenyaya/yayabank.git
cd yayabank/services/account-service
./mvnw spring-boot:run
```

Sous Windows, utiliser `.\mvnw.cmd spring-boot:run`.
PostgreSQL démarre automatiquement. État du service : http://localhost:8080/actuator/health

## Architecture cible

| Service | Responsabilité | Statut |
|---|---|---|
| Compte | Soldes et écritures | En cours |
| Virement | Cycle de vie d'un virement | Prévu |
| Fraude | Règles de contrôle | Prévu |
| Notification | Envoi des alertes | Prévu |

Les choix techniques sont expliqués dans les [ADR](docs/adr).

## Technologies et avancement

| Domaine | En place | Prévu |
|---|---|---|
| Backend | Java 25, Spring Boot, Maven | API REST, OpenAPI / Swagger |
| Données | PostgreSQL, configuration JPA et Flyway | Premières migrations et entités |
| Tests | JUnit, Testcontainers | Mockito |
| Conteneurs | Docker, Docker Compose | Publication des images |
| CI et qualité | GitHub Actions | SonarQube, Trivy |
| Déploiement | | Kubernetes, Helm, Argo CD |
| Cloud | | AWS (ECR, EKS, RDS), Terraform |
| Observabilité | Actuator | Prometheus, Grafana, OpenTelemetry |
| Sécurité | | Spring Security, Keycloak, OAuth2, JWT |
| Frontend | | Angular, TypeScript, RxJS |
| Messagerie | | Kafka, RabbitMQ |

## Méthode de travail

- Une issue, une branche et une Pull Request par tâche
- Commits conventionnels (`feat:`, `fix:`, `test:`, `docs:`)
- CI obligatoire avant chaque fusion dans `main`