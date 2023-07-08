# Récupération d'un système solaire
Récupère les informations d'un système solaire avec ses planètes.

## Authentification
N/A

## URL
`GET /api/solarsystems/:solar_system_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| solar_system_id | number | Identifiant du système solaire |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant du système solaire |
| name | string | Nom du système solaire |
| planets.id | number | Identifiant de la planète |
| planets.name | string | Nom de la planète|
| planets.position | number | Position de la planète |
| planets.user_id | number | Identifiant du propriétaire de la planète |

_Exemple :_
```json
{
  "id": 51,
  "name": "Tawumila",
  "planets": [
    {
      "id": 341,
      "name": "Xarax",
      "position": 8,
      "user_id": 0
    }, {
      "id": 342,
      "name": "Bignis",
      "position": 8,
      "user_id": 0
    }
  ]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Système solaire non trouvé |
| 500 | Erreur interne du serveur |
