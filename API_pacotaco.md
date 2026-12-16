# API — PACOTACO (Chez Paco)

## 1. Ressources

- **Menus** (`/v1/menus`) : les 8 menus proposés, la mise en avant sur l'accueil et le détail d'un menu.
- **Plats** (`/v1/plats`) : les plats individuels et garnitures à la carte.
- **Emplacements** (`/v1/emplacements`) : les lieux et horaires du food truck dans la semaine.
- **Paniers** (`/v1/paniers`) : la sélection en cours avant validation de la commande.
- **Commandes** (`/v1/commandes`) : les précommandes, la file d'attente et l'état de préparation.
- **Sessions** (`/v1/sessions`) : la connexion de l'administrateur.
- **Pages** (`/v1/pages`) : les pages d'information fixes (comme la confidentialité / RGPD).
- **Contacts** (`/v1/contacts`) : les coordonnées et horaires de contact du camion.
- **Statistiques** (`/v1/statistiques`) : les ventes et revenus du mois pour Paco.
- **Fidélité** (`/v1/fidelites`) : les points et avantages fidélité des clients.

---

## 2. Endpoints (`/v1`)

| Méthode | URL | Description | Envoie | Reçoit | Codes |
|---|---|---|---|---|---|
| GET | `/v1/menus` | Lister les 8 menus (`?en-avant=true`, `?vegetarien=true`) | — | Liste de menus | 200, 400 |
| GET | `/v1/menus/{id}` | Voir le détail d'un menu (ingrédients, allergènes, dispo) | — | Le menu demandé | 200, 404 |
| POST | `/v1/menus` | Ajouter un menu (Admin) | Un menu | Le menu créé | 201, 400, 401 |
| PATCH | `/v1/menus/{id}` | Modifier un menu ou sa disponibilité (Admin) | Champs modifiés | Le menu mis à jour | 200, 400, 401, 404 |
| GET | `/v1/plats` | Lister les plats à la carte (`?categorie=sauce`) | — | Liste de plats | 200, 400 |
| GET | `/v1/plats/{id}` | Voir le détail d'un plat | — | Le plat demandé | 200, 404 |
| GET | `/v1/emplacements` | Voir les emplacements et horaires de la semaine | — | Liste d'emplacements | 200, 500 |
| PATCH | `/v1/emplacements/{id}` | Modifier l'emplacement actif du camion (Admin) | Lieu / statut | L'emplacement mis à jour | 200, 400, 401, 404 |
| POST | `/v1/paniers` | Créer un panier | Lignes initiales | Le panier créé | 201, 400 |
| GET | `/v1/paniers/{id}` | Voir le contenu du panier avant validation | — | Le panier demandé | 200, 404 |
| PATCH | `/v1/paniers/{id}` | Modifier les quantités ou menus du panier | Lignes modifiées | Le panier mis à jour | 200, 400, 404 |
| POST | `/v1/commandes` | Valider une précommande et réserver un créneau | Une commande | La commande créée | 201, 400, 409 |
| GET | `/v1/commandes` | Lister les commandes (`?statut=nouvelle&page=1&limite=20`) | — | Liste paginée de commandes | 200, 400, 401 |
| GET | `/v1/commandes/{id}` | Suivre l'état d'une commande et sa place dans la file | — | La commande demandée | 200, 404 |
| PATCH | `/v1/commandes/{id}` | Changer le statut (`validee`, `en_preparation`, `prete`) (Admin) | Nouveau statut | La commande mise à jour | 200, 400, 401, 404 |
| DELETE | `/v1/commandes/{id}` | Annuler une commande avant préparation | — | — | 204, 404, 409 |
| POST | `/v1/sessions` | Connecter l'administrateur | Email, mot de passe | Token et rôle | 201, 400, 401 |
| GET | `/v1/pages/{slug}` | Récupérer une page légale (ex : `confidentialite`) | — | Contenu de la page | 200, 404 |
| GET | `/v1/contacts` | Récupérer les coordonnées de contact du food truck | — | Infos de contact | 200, 500 |
| GET | `/v1/statistiques` | Consulter les ventes et revenus (`?periode=mois`) (Admin) | — | Statistiques agrégées | 200, 400, 401 |
| GET | `/v1/fidelites/{id}` | Consulter les points de fidélité d'un client | — | Le compte fidélité | 200, 401, 404 |

---

## 3. Exemples JSON par ressource

### Menu (`GET /v1/menus/1`)

```json
{
  "id": 1,
  "nom": "Menu 1 - Le Classique",
  "description": "Tacos boeuf grillé, sauce fromagère, frites et boisson.",
  "ingredients": ["tortilla blé", "boeuf", "sauce fromagère", "cheddar", "frites"],
  "allergenes": ["gluten", "lait"],
  "photo": "/images/menus/classique.jpg",
  "prix": 9.9,
  "vegetarien": false,
  "en_avant": true,
  "disponible": true
}
```

### Plat (`GET /v1/plats/3`)

```json
{
  "id": 3,
  "nom": "Tacos poulet",
  "categorie": "tacos",
  "prix": 8.5,
  "vegetarien": false,
  "allergenes": ["gluten", "lait"],
  "disponible": true
}
```

### Emplacement (`GET /v1/emplacements`)

```json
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

### Panier (`GET /v1/paniers/42`)

```json
{
  "id": 42,
  "lignes": [
    {
      "menuId": 1,
      "nom": "Menu 1 - Le Classique",
      "quantite": 2,
      "prixUnitaire": 9.9
    }
  ],
  "total": 19.8
}
```

### Commande (`POST /v1/commandes`)

**Requête :**

```json
{
  "panierId": 42,
  "client": "Nathan",
  "telephone": "0612345678",
  "retrait": "12:30"
}
```

**Réponse (`201`) :**

```json
{
  "id": 12,
  "client": "Nathan",
  "retrait": "12:30",
  "statut": "nouvelle",
  "positionFile": 3,
  "lignes": [
    {
      "menuId": 1,
      "quantite": 2
    }
  ],
  "total": 19.8,
  "liens": {
    "self": "/v1/commandes/12",
    "annuler": "/v1/commandes/12",
    "menus": "/v1/menus"
  }
}
```

### Session (`POST /v1/sessions`)

**Requête :**

```json
{
  "email": "paco@chezpaco.fr",
  "motDePasse": "monMotDePasse"
}
```

**Réponse (`201`) :**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "role": "admin",
  "expireLe": "2026-12-16T20:00:00Z"
}
```

### Page (`GET /v1/pages/confidentialite`)

```json
{
  "slug": "confidentialite",
  "titre": "Politique de confidentialité",
  "contenu": "Vos données (prénom, téléphone) servent uniquement à préparer et suivre votre précommande.",
  "miseAJour": "2026-12-01"
}
```

### Contact (`GET /v1/contacts`)

```json
{
  "nom": "Chez Paco",
  "adresse": "Place du Capitole, 31000 Toulouse",
  "horaires": "Du mardi au samedi, 11:30 - 14:30 et 18:30 - 22:00",
  "telephone": "0601020304",
  "email": "contact@chezpaco.fr"
}
```

### Statistiques (`GET /v1/statistiques?periode=mois`)

```json
{
  "periode": "mois",
  "revenus": 4280.5,
  "nombreCommandes": 395,
  "classementMenus": [
    {
      "menuId": 1,
      "nom": "Menu 1 - Le Classique",
      "ventes": 142
    },
    {
      "menuId": 4,
      "nom": "Menu 4 - Le Végé",
      "ventes": 89
    }
  ]
}
```

### Fidélité (`GET /v1/fidelites/7`)

```json
{
  "id": 7,
  "client": "Liam",
  "points": 80,
  "palierProchain": 100,
  "recompenseDisponible": false
}
```

---

## 4. Exemples JSON d'erreurs

Toutes les erreurs utilisent le même format (`erreur`, `message`, et `champ` quand un champ précis est invalide) :

**`400 Bad Request` (donnée invalide) :**

```json
{
  "erreur": "QUANTITE_INVALIDE",
  "message": "La quantité doit être supérieure à 0",
  "champ": "lignes[0].quantite"
}
```

**`401 Unauthorized` (connexion refusée ou token manquant) :**

```json
{
  "erreur": "IDENTIFIANTS_INVALIDES",
  "message": "L'email ou le mot de passe est incorrect",
  "champ": "motDePasse"
}
```

**`404 Not Found` (ressource introuvable) :**

```json
{
  "erreur": "MENU_INTROUVABLE",
  "message": "Aucun menu trouvé avec cet identifiant",
  "champ": "id"
}
```

**`409 Conflict` (action impossible dans l'état actuel) :**

```json
{
  "erreur": "ANNULATION_IMPOSSIBLE",
  "message": "La commande est déjà en préparation et ne peut plus être annulée",
  "champ": "statut"
}
```

---
