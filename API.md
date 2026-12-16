## API

**Contrat**

| Méthode | URL | Description | Envoie | Reçoit | Code |
|---|---|---|---|---|---|
| GET | /v1/plats | Lister le menu | - | Listes de plats | 200 |
| POST | /v1/commandes | Passer une précommande | Une commande | La commande créée | 201, 400, 409|
