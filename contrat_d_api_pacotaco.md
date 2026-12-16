# Contrat d'API — PACOTACO (Chez Paco)

Architecture RESTful (Niveau 2 de Richardson) conçue pour alimenter le site _Mobile First_, la borne de commande et l'écran cuisine depuis un back-end unique en Go.

## 1. Endpoints nécessaires pour les écrans de la maquette

| **Écran de la maquette** | **Endpoint** | **Données nécessaires / action** |
| --- | --- | --- |
| Accueil | GET /v1/menus/a-la-une | Nom, visuel, prix et mise en avant des menus. |
| Connexion | POST /v1/auth/sessions | Vérifie e-mail et mot de passe ; renvoie la session et le rôle. |
| Le menu | GET /v1/menus | Liste des huit menus : nom, photo, description courte et prix. |
| Fiche Menu 1 à 8 | GET /v1/menus/{menuId} | Détail du menu choisi : description, ingrédients, allergènes, photo, prix, disponibilité. |
| Validation de commande | GET /v1/paniers/{panierId} | Menu sélectionné, quantité, prix et total avant validation. |
| Validation de commande | POST /v1/commandes | Crée la commande à partir du panier et renvoie son identifiant et son statut. |
| Suivi / confirmation | GET /v1/commandes/{commandeId} | Statut, récapitulatif, montant et éventuelle position dans la file. |
| Confidentialité | GET /v1/pages/confidentialite | Texte de la politique de confidentialité. |
| On se retrouve ? / contact | GET /v1/contacts | Adresse, horaires, téléphone et courriel affichés. |
| Admin : liste des menus | GET /v1/admin/menus | Menus existants et informations utiles pour les gérer. |
| Admin : modifier un menu | PATCH /v1/admin/menus/{menuId} | Met à jour les champs modifiés : nom, prix, description ou disponibilité. |
| Ajouter menu | POST /v1/admin/menus | Crée un menu avec nom, description, prix et image. |
| Commande reçue / préparation | GET /v1/commandes/{commandeId} | État actuel de la commande et message de progression. |
| Nouvelle commande / notification | GET /v1/admin/commandes?statut=nouvelle | Commandes reçues à afficher à l’administrateur. |
| C’est validé ! | PATCH /v1/admin/commandes/{commandeId} | Passe la commande au statut validée ou en préparation. |
| Mes stats (du mois) | GET /v1/admin/statistiques?periode=mois | Menus les plus vendus, revenus et classement du mois. |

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
