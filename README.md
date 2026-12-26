# MSOA - Travail individuel d'Amal

Module *Microservice-oriented Architectures* (Prof. Zouheir BANOU), Master Big Data & Data Science.

Ce dépôt regroupe **ma partie** des labs. Elle est extraite du dépôt d'équipe
[DOUAEM449/MSOA-E-com-Microservices](https://github.com/DOUAEM449/MSOA-E-com-Microservices),
avec l'historique des commits. Mon microservice principal est **Inventory** (ports 8083 et 50051).

## Mon travail par lab

| Lab | Travail | Où |
|---|---|---|
| Lab 2 - Microservices | Service Inventory : consultation, vérification, réservation et libération du stock ; intégration avec Orders | [`services/inventory/`](services/inventory/) |
| Lab 3 - Contrat d'API | Contrat des endpoints d'Inventory | [`API_CONTRACT.md`](services/inventory/API_CONTRACT.md) |
| Lab 4 - Kafka | Intégration des événements Kafka et service Analytics | [`services/analytics/`](services/analytics/), [guide](LAB4_KAFKA.md), [captures](docs/screenshots/lab4/) |
| Lab 5 - Découverte de services | Découverte dynamique (Q2, Q3, 5a à 5e), suivi de l'activité HTTP | [réponses](docs/lab5-answers.md), [captures](docs/lab5-evidence/amal/) |
| Lab 6 - Docker | Conteneurisation d'Inventory | [rapport](docs/lab6-inventory.md), [réponses](docs/lab6-inventory-answers.md) |
| Lab 7 - Kubernetes | 3 réplicas, Service, répartition NGINX | [rapport et captures](docs/lab7-inventory/), [`k8s/`](services/inventory/k8s/) |
| Lab 8, problème 1 | Migration vers PostgreSQL avec volume persistant | [réponses](docs/lab8-inventory/README.md), [déploiement](docs/lab8-inventory/DEPLOY.md) |
| Lab 8, problème 2 | Saga : réservations idempotentes et première version de l'orchestrateur | [réponses](docs/lab8-saga.md) |
| Lab 8, problème 3 | CQRS : événements de stock et service Dashboard | [`services/dashboard/`](services/dashboard/), [réponses](docs/lab8-cqrs.md) |

## Images et dépôts des microservices

| Service | GitHub | Docker Hub |
|---|---|---|
| Inventory | [inventory-service](https://github.com/amal4567/inventory-service) | [amalguerdani/inventory-service](https://hub.docker.com/r/amalguerdani/inventory-service) |
| Dashboard | [dashboard-service](https://github.com/amal4567/dashboard-service) | [amalguerdani/dashboard-service](https://hub.docker.com/r/amalguerdani/dashboard-service) |

## À savoir

- Des commits de coéquipiers apparaissent dans l'historique, car ils ont touché les mêmes fichiers
  (gRPC, Analytics, API Gateway). Leur auteur est conservé.
- Les fichiers de l'API Gateway et certains documents sont partagés : ils ne fonctionnent ou ne se
  lisent en entier qu'avec le dépôt d'équipe.
