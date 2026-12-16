# Contrat d'API — PACOTACO (Chez Paco)

Architecture RESTful (Niveau 2 de Richardson) conçue pour alimenter le site _Mobile First_, la borne de commande et l'écran cuisine depuis un back-end unique en Go.

## 1. Endpoints (`/v1`)

| Méthode    | URL                     | Description                                                 | Envoie              | Reçoit                     | Codes HTTP          |
| ---------- | ----------------------- | ----------------------------------------------------------- | ------------------- | -------------------------- | ------------------- |
| **GET**    | `/v1/plats`             | Lister et filtrer le menu (`?vegetarien=true`, `?q=poulet`) | \-                  | Liste de plats             | `200`               |
| **GET**    | `/v1/plats/{id}`        | Consulter le détail d'un plat et ses allergènes             | \-                  | Le plat demandé            | `200`, `404`        |
| **POST**   | `/v1/plats`             | Ajouter un nouveau menu à la carte (Admin)                  | Un objet plat       | Le plat créé               | `201`, `400`        |
| **PATCH**  | `/v1/plats/{id}`        | Modifier le prix ou la disponibilité d'un plat (Admin)      | Champs modifiés     | Le plat mis à jour         | `200`, `400`, `404` |
| **GET**    | `/v1/emplacements`      | Localiser le food truck et voir ses horaires                | \-                  | Liste d'emplacements       | `200`               |
| **PATCH**  | `/v1/emplacements/{id}` | Mettre à jour le lieu actif du camion (Admin)               | Nouveau lieu/statut | L'emplacement mis à jour   | `200`, `400`, `404` |
| **POST**   | `/v1/commandes`         | Passer une précommande et réserver un créneau               | Une commande        | La commande créée          | `201`, `400`, `409` |
| **GET**    | `/v1/commandes`         | Lister la file d'attente paginée (`?page=1&limite=20`)      | \-                  | Liste paginée de commandes | `200`               |
| **GET**    | `/v1/commandes/{id}`    | Suivre l'état d'une commande et le coupe-file               | \-                  | La commande demandée       | `200`, `404`        |
| **PATCH**  | `/v1/commandes/{id}`    | Changer le statut (`en_preparation`, `prete`)               | Nouveau statut      | La commande mise à jour    | `200`, `400`, `404` |
| **DELETE** | `/v1/commandes/{id}`    | Annuler une commande avant sa préparation                   | \-                  | \-                         | `204`, `404`, `409` |

## 2. Exemples de représentations JSON

### Ressource : Un plat (`GET /v1/plats/1`)

```
{
  "id": 1,
  "nom": "Menu 1 - Le classique",
  "description": "Tacos de boeuf grillé, sauce fromagère, cheddar fondu et coriandre fraîche.",
  "prix": 9.9,
  "vegetarien": false,
  "disponible": true,
  "allergenes": ["gluten", "lait"]
}

```

### Ressource : Un emplacement (`GET /v1/emplacements`)

```
[
  {
    "id": 1,
    "lieu": "Place du Capitole, Toulouse",
    "jour": "Mercredi",
    "horaires": "11:30 - 14:30",
    "actif": true
  }
]

```

### Ressource : Une précommande (`POST /v1/commandes` → `201 Created`)

**Corps envoyé (Requête) :**

{ "client": "Nathan", "telephone": "0612345678", "retrait": "12:30", "lignes": \[ { "platId": 1, "quantite": 2 }, { "platId": 3, "quantite": 1 } \] }

**Corps reçu (Réponse avec bonus liens hypermédia HATEOAS) :**

```
{
  "id": 12,
  "client": "Nathan",
  "retrait": "12:30",
  "statut": "en_preparation",
  "lignes": [
    { "platId": 1, "quantite": 2 },
    { "platId": 3, "quantite": 1 }
  ],
  "total": 29.3,
  "liens": {
    "self": "/v1/commandes/12",
    "annuler": "/v1/commandes/12",
    "plats": "/v1/plats"
  }
}

```

## 3. Format d'erreur JSON uniformisé

Toutes les erreurs de l'API respectent cette structure unique, accompagnée du code HTTP sémantique adapté (`400`, `404`, `409`, `500`) :

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

```

```
{
  "erreur": "QUANTITE_INVALIDE",
  "message": "La quantité doit être supérieure à 0",
  "champ": "lignes[0].quantite"
}

```
