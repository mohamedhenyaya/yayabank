\# YayaBank



Application bancaire fullstack en microservices, avec une chaîne CI/CD complète,

du commit au déploiement sur AWS.



> Projet de démonstration : toutes les données sont fictives.



\*\*Statut : en cours de développement.\*\* Prochaine étape : le service Compte.



\## Fonctionnalités prévues



\- Consultation des comptes et des opérations

\- Virements entre comptes

\- Contrôle antifraude

\- Notifications client



\## Architecture



| Service | Responsabilité |

|---|---|

| Compte | Soldes et écritures |

| Virement | Cycle de vie d'un virement |

| Fraude | Règles de contrôle |

| Notification | Envoi des alertes |



Les choix techniques sont expliqués dans les \[ADR](docs/adr).



\## Technologies et avancement



| Domaine | Technologies | Statut |

|---|---|---|

| Backend | Java, Spring Boot, Spring Data JPA, Hibernate, Maven | Prévu |

| API | REST, OpenAPI / Swagger | Prévu |

| Données | PostgreSQL, Flyway | Prévu |

| Tests | JUnit, Mockito, Testcontainers | Prévu |

| Conteneurs | Docker, Docker Compose | Prévu |

| CI et qualité | GitHub Actions, SonarQube, Trivy | Prévu |

| Déploiement | Kubernetes, Helm, Argo CD | Prévu |

| Cloud | AWS (ECR, EKS, RDS), Terraform | Prévu |

| Observabilité | Prometheus, Grafana, OpenTelemetry | Prévu |

| Sécurité | Spring Security, Keycloak, OAuth2, JWT | Prévu |

| Frontend | Angular, TypeScript, RxJS | Prévu |

| Messagerie | Kafka, RabbitMQ | Prévu |



\## Méthode de travail



\- Une issue, une branche et une Pull Request par tâche

\- Commits conventionnels (`feat:`, `fix:`, `test:`, `docs:`)

\- Relecture de chaque Pull Request avant fusion

