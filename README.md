# DevOps Trainer

Plateforme d'entraînement DevOps par scénarios : mise en situation, choix multiples, feedback pédagogique immédiat.

## Statut

🚧 En construction : MVP en cours de développement

## Concept

L'utilisateur est confronté à un scénario (incident de production, panne réseau, dérive de coûts...), répond à une série de questions à choix multiples, et reçoit une explication pour chaque réponse. L'objectif : s'entraîner au diagnostic DevOps par la mise en situation théorique.

## Stack prévue

- **Backend** : Flask + SQLAlchemy
- **Frontend** : à définir
- **Base de données** : MariaDB/MySQL
- **CI/CD** : GitHub Actions
- **Déploiement** : Ansible, sur l'infrastructure définie dans [infra-aws](https://github.com/flo-devops-lab/infra-aws)

## Roadmap MVP

- [ ] API REST (scénarios, sessions, résultats)
- [ ] Authentification minimale
- [ ] Frontend
- [ ] Containerisation (Docker)
- [ ] Pipeline CI/CD (branche protégée, PR, tests automatiques)
- [ ] Déploiement automatisé
