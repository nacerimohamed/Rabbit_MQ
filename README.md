# 🎬 Rabbit_MQ - Système de Réservation de Cinéma (Microservices)

[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)

## Architecture
Ce projet utilise **RabbitMQ** comme message broker pour une communication asynchrone entre les microservices :

- **API Gateway** : Point d'entrée unique de l'application (PHP).
- **Microservice Films** : Gère le catalogue et les détails des films.
- **Microservice Projections** : Gère les séances, les salles et les horaires.
- **Microservice Réservations** : Gère les commandes, places disponibles et paiements.

## 🛠 Technologies
- RabbitMQ (message broker)
- Docker & Docker Compose
- PHP (avec Composer) pour la logique backend
- JavaScript pour l'interactivité ou consommateurs Node.js

## ⚙️ Installation et exécution

### Cloner le projet
```bash
git clone https://github.com/nacerimohamed/Rabbit_MQ.git
cd Rabbit_MQ
```

## Lancer tous les services
```
docker-compose up --build -d
```
 ## Structure globale du projet
 ```
Rabbit_MQ/
├── api-gateway/               # Point d'entrée unique
├── microservice-films/        # Gestion des films
├── microservice-projections/  # Gestion des séances
├── microservice-reservations/ # Gestion des réservations
├── docker-compose.yml         # Configuration multi-conteneurs Docker
└── .env                       # Variables d'environnement
```





