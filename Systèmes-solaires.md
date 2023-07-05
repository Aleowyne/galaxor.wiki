# Récupération d'un système solaire
Récupère les informations d'un système solaire avec ses planètes.

<br/>

## Authentification
N/A

<br/>

## URL
`GET /api/solarsystems/:solar_system_id`

<br/>

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| solar_system_id | number | Identifiant du système solaire |

### Body
N/A

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant du système solaire |
| name | string | Nom du système solaire |
| planets.id | number | Identifiant de la planète |
| planets.name | string | Nom de la planète|
| planets.position | number | Position de la planète |
| planets.user_id | number | Identifiant du propriétaire de la planète |

#### _Exemple de réponse_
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

<br/>

### Code 404
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| error | string | Message d'erreur |

#### _Exemple de réponse_
```json
{
  "error": "Système solaire non trouvé"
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