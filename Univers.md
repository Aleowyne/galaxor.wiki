# Création d'un univers
Crée un univers avec ses galaxies, systèmes solaires et planètes.

## Authentification
N/A

## URL
`POST /api/universes`

## Requête
### Paramètres d'URL
N/A

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'univers |
| name | string | Nom de l'univers |
| galaxies.id | number | Identifiant de la galaxie |
| galaxies.name | string | Nom de la galaxie |
| galaxies.solar_systems.id | number | Identifiant du système solaire |
| galaxies.solar_systems.name | string | Nom du système solaire |
| galaxies.solar_systems.planets.id | number | Identifiant de la planète |
| galaxies.solar_systems.planets.name | string | Nom de la planète|
| galaxies.solar_systems.planets.position | number | Position de la planète |
| galaxies.solar_systems.planets.user_id | number | Identifiant du propriétaire de la planète |

_Exemple :_
```json
{
  "id": 2,
  "name": "Mufebesius",
  "galaxies": [
    {
      "id": 6,
      "name": "Tulide",
      "solar_systems": [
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
      ]
    }
  ]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 500 | Création de l'univers a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Récupération d'une liste d'univers
Récupère les informations de tous les univers avec leurs galaxies, systèmes solaires et planètes.

## Authentification
N/A

## URL
`GET /api/universes`

## Requête
### Paramètres d'URL
N/A

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| universes.id | number | Identifiant de l'univers |
| universes.name | string | Nom de l'univers |
| universes.galaxies.id | number | Identifiant de la galaxie |
| universes.galaxies.name | string | Nom de la galaxie |
| universes.galaxies.solar_systems.id | number | Identifiant du système solaire |
| universes.galaxies.solar_systems.name | string | Nom du système solaire |
| universes.galaxies.solar_systems.planets.id | number | Identifiant de la planète |
| universes.galaxies.solar_systems.planets.name | string | Nom de la planète|
| universes.galaxies.solar_systems.planets.position | number | Position de la planète |
| universes.galaxies.solar_systems.planets.user_id | number | Identifiant du propriétaire de la planète |

_Exemple :_
```json
{
  "universes": [
    {
      "id": 2,
      "name": "Mufebesius",
      "galaxies": [
        {
          "id": 6,
          "name": "Tulide",
          "solar_systems": [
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
          ]
        }
      ]
    }
  ]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 500 | Erreur interne du serveur |

<br/>

# Récupération d'un univers
Récupère les informations d'un univers avec ses galaxies, systèmes solaires et planètes.

## Authentification
N/A

## URL
`GET /api/universes/:universe_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| universe_id | number | Identifiant de l'univers |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'univers |
| name | string | Nom de l'univers |
| galaxies.id | number | Identifiant de la galaxie |
| galaxies.name | string | Nom de la galaxie |
| galaxies.solar_systems.id | number | Identifiant du système solaire |
| galaxies.solar_systems.name | string | Nom du système solaire |
| galaxies.solar_systems.planets.id | number | Identifiant de la planète |
| galaxies.solar_systems.planets.name | string | Nom de la planète|
| galaxies.solar_systems.planets.position | number | Position de la planète |
| galaxies.solar_systems.planets.user_id | number | Identifiant du propriétaire de la planète |

_Exemple :_
```json
{
  "id": 2,
  "name": "Mufebesius",
  "galaxies": [
    {
      "id": 6,
      "name": "Tulide",
      "solar_systems": [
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
      ]
    }
  ]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Univers non trouvé |
| 500 | Erreur interne du serveur |
