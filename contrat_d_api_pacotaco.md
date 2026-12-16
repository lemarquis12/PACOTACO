# Contrat d'API — PACOTACO (Chez Paco)

Architecture RESTful (Niveau 2 de Richardson) conçue pour alimenter le site *Mobile First*, la borne de commande et l'écran cuisine depuis un back-end unique en Go.

## 1. Spécification des Endpoints par écran (`/v1`)

| Écran de la maquette | Méthode | URL | Description & Besoin métier | Envoie (Requête) | Reçoit (Réponse) | Codes HTTP | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Accueil** | **GET** | `/v1/plats?aLaUne=true` | Mettre en avant les menus phares sur la page d'accueil | \- | Liste des plats à la une | `200` | 
| **Accueil / Emplacement / Contact** | **GET** | `/v1/emplacements` | Localiser le food truck, voir ses horaires et coordonnées | \- | Liste d'emplacements | `200` | 
| **Connexion (Admin)** | **POST** | `/v1/sessions` | Authentifier l'administrateur et ouvrir une session | Identifiants (`email`, `mdp`) | Token de session & rôle | `201`, `400`, `401` | 
| **Le menu** | **GET** | `/v1/plats` | Lister et filtrer les 8 menus (`?vegetarien=true`) | \- | Liste complète des plats | `200` | 
| **Fiche Menu 1 à 8** | **GET** | `/v1/plats/{id}` | Consulter le détail d'un menu (prix, photo, allergènes) | \- | Le plat demandé | `200`, `404` | 
| **Validation de commande** | **POST** | `/v1/commandes` | Passer une précommande et réserver un créneau de retrait | Une commande (`client`, `lignes`) | La commande créée + ID | `201`, `400`, `409` | 
| **Suivi / C'est validé !** | **GET** | `/v1/commandes/{id}` | Suivre l'état de la commande et la position dans la file | \- | La commande demandée | `200`, `404` | 
| **Suivi (Annulation client)** | **DELETE** | `/v1/commandes/{id}` | Annuler une commande avant le début de sa préparation | \- | \- | `204`, `404`, `409` | 
| **Confidentialité (RGPD)** | **GET** | `/v1/pages/confidentialite` | Afficher le texte légal de la politique de confidentialité | \- | Contenu de la page | `200`, `404` | 
| **Admin : Ajouter menu** | **POST** | `/v1/plats` | Créer un nouveau menu à la carte | Un objet plat | Le plat créé | `201`, `400`, `401` | 
| **Admin : Modifier un menu** | **PATCH** | `/v1/plats/{id}` | Mettre à jour le prix, la description ou la disponibilité | Champs modifiés | Le plat mis à jour | `200`, `400`, `404` | 
| **Admin : Modifier lieu** | **PATCH** | `/v1/emplacements/{id}` | Changer l'emplacement actif du food truck | Nouveau lieu / statut | L'emplacement mis à jour | `200`, `400`, `404` | 
| **Admin : File d'attente** | **GET** | `/v1/commandes` | Lister les commandes reçues (`?page=1&statut=nouvelle`) | \- | Liste paginée de commandes | `200`, `401` | 
| **Admin : Valider / Préparer** | **PATCH** | `/v1/commandes/{id}` | Passer le statut à `en_preparation` ou `prete` | Nouveau statut | La commande mise à jour | `200`, `400`, `404` | 
| **Admin : Mes stats (du mois)** | **GET** | `/v1/statistiques?periode=mois` | Afficher les meilleurs menus, revenus et classements | \- | Statistiques agrégées | `200`, `401` | 

## 2. Exemples de représentations JSON

### Ressource : Un plat (`GET /v1/plats/1`)

```json
{
  "id": 1,
  "nom": "Menu 1 - Le classique",
  "description": "Tacos de boeuf grillé, sauce fromagère, cheddar fondu et coriandre fraîche.",
  "prix": 9.9,
  "vegetarien": false,
  "aLaUne": true,
  "disponible": true,
  "allergenes": ["gluten", "lait"]
}
```

### Ressource : Un emplacement (`GET /v1/emplacements`)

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

### Ressource : Une précommande (`POST /v1/commandes` → `201 Created`)

**Corps envoyé (Requête) :**

```json
{
  "client": "Nathan",
  "telephone": "0612345678",
  "retrait": "12:30",
  "lignes": [
    { "platId": 1, "quantite": 2 },
    { "platId": 3, "quantite": 1 }
  ]
}
```

**Corps reçu (Réponse avec bonus liens hypermédia HATEOAS) :**

```json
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

Toutes les erreurs de l'API respectent cette structure unique, accompagnée du code HTTP sémantique adapté (`400`, `401`, `404`, `409`, `500`) :

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "erreur": "QUANTITE_INVALIDE",
  "message": "La quantité doit être supérieure à 0",
  "champ": "lignes[0].quantite"
}
```
## À vérifier avant l'oral

| Vérification | OK ? |
| --- | --- |
| Les URL sont des noms au pluriel, sans verbe | <br> |
| Chaque action utilise la bonne méthode HTTP | <br> |
| Aucun GET ne modifie de données | <br> |
| Chaque endpoint a son code de succès et ses codes d'erreur | <br> |
| Les filtres et la pagination passent en paramètres | <br> |
| Toutes les erreurs ont la même forme JSON | <br> |
| Les routes commencent par /v1 | <br> |
| Bonus : des liens hypermédia dans les réponses | <br> |
