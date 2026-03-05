# Réflexion : communication entre les composants

## 5. Comment communiquent la BDD, le serveur et le front ?

### Base de données ↔ Serveur

- **Protocole** : le serveur Node (TypeORM) se connecte à PostgreSQL en **TCP**, sur le port **5432**.
- **Rôle** : le serveur est le **seul** à parler à la BDD. Il exécute du SQL (requêtes, transactions) via le driver `pg` et l’ORM TypeORM.
- **En Docker** : le serveur utilise l’hôte `postgres` (nom du service dans le compose) et les variables d’environnement (`DB_HOST`, `DB_PASSWORD`, etc.) pour établir la connexion. La BDD n’initie jamais de requête vers le serveur.

### Serveur ↔ Front (navigateur)

- **Protocole** : **HTTP/HTTPS** (REST). Le front (React) tourne dans le **navigateur** et envoie des requêtes (GET, POST, etc.) vers l’API du serveur.
- **Rôle** : le front appelle des **URLs** (ex. `POST /api/users`, `GET /api/addresses`). Le serveur répond en JSON. Il n’y a pas de connexion persistante type WebSocket dans cette app.
- **En local (dev)** : le client Vite tourne sur un port (ex. 5173) et le proxy redirige `/api` vers `http://localhost:3000` (le serveur).
- **En Docker** : le navigateur charge la page depuis le **client** (nginx sur le port 80). Les appels à `/api` partent vers la même origine ; nginx fait un **reverse proxy** vers le conteneur `server:3000`. Donc : **navigateur → nginx (client) → serveur → réponse**.

### Schéma récapitulatif

```
[Navigateur]  ←→  HTTP (REST)  ←→  [Serveur Node]
                                        ↕
                                  TCP (port 5432)
                                        ↕
                                 [PostgreSQL]
```

- La BDD et le serveur communiquent en **TCP (PostgreSQL)**.
- Le front et le serveur communiquent en **HTTP (API REST)**.
