# Récupération d'une galaxie
Récupère les informations d'une galaxie avec ses systèmes solaires et planètes.

<br/>

## Authentification
N/A

<br/>

## URL
`GET /api/galaxies/:galaxy_id`

<br/>

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| galaxy_id | number | Identifiant de la galaxie |

### Body
N/A

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de la galaxie |
| name | string | Nom de la galaxie |
| solar_systems.id | number | Identifiant du système solaire |
| solar_systems.name | string | Nom du système solaire |
| solar_systems.planets.id | number | Identifiant de la planète |
| solar_systems.planets.name | string | Nom de la planète|
| solar_systems.planets.position | number | Position de la planète |
| solar_systems.planets.user_id | number | Identifiant du propriétaire de la planète |

#### _Exemple de réponse_
```json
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
```

<br/>

### Code 404
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| error | string | Message d'erreur |

#### _Exemple de réponse_
```json
{
  "error": "Galaxie non trouvée"
}
```

<br/>

### Code 500
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| error | string | Message d'erreur |

#### _Exemple de réponse_
```json
{
  "error": "Erreur interne du serveur"
}
```