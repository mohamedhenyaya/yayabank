\# ADR 0001 : Architecture microservices



\- Statut : accepté

\- Date : 2026-12-30



\## Contexte

YayaBank est un projet de démonstration : une application bancaire simplifiée

(comptes, virements, notifications) avec des données fictives. Il vise à montrer

la conception d'une application fullstack et son déploiement automatisé, du

commit jusqu'à AWS.



\## Décision

L'application est découpée selon les responsabilités métier :

\- Compte : soldes et écritures, avec une cohérence forte

\- Virement : cycle de vie d'un virement

\- Fraude : règles de contrôle, qui changent souvent

\- Notification : envoi des alertes, sans bloquer les virements



Chaque service qui stocke des données possède sa propre base. Les services

sont ajoutés un par un, en commençant par Compte.



\## Alternatives envisagées

\- Monolithe modulaire : plus simple à développer, tester et déployer. Ce serait

&#x20; mon premier choix pour une petite équipe. Il est écarté car le projet vise

&#x20; aussi à pratiquer les systèmes distribués.

\- Découpage plus fin (débit et crédit séparés) : écarté, car il imposerait une

&#x20; transaction distribuée sans bénéfice métier.



\## Inconvénients acceptés

\- Les appels réseau peuvent échouer : il faut des délais et des relances.

\- Les données entre services sont cohérentes à terme, pas immédiatement.

\- Le déploiement et le diagnostic demandent plus d'outils.

