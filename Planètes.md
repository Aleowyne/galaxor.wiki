# Récupération d'une liste de planètes
Récupère les informations de toutes les planètes.

## Authentification
N/A

## URL
`GET /api/planets`

## Requête
### Paramètres d'URL
N/A

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| planets.id | number | Identifiant de la planète |
| planets.name | string | Nom de la planète |
| planets.position | number | Position de la planète |
| planets.user_id | number | Identifiant du propriétaire de la planète |
| planets.username | string | Nom du propriétaire de la planète |

_Exemple :_
```json
{
  "planets": [
    {
      "id": 341,
      "name": "Xarax",
      "position": 8,
      "user_id": 10,
      "username": "Mister"
    }, {
      "id": 342,
      "name": "Bignis",
      "position": 8,
      "user_id": 0,
      "username": ""
    }
  ]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 500 | Erreur interne du serveur |

<br/>

# Récupération d'une planète
Récupère les informations d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de la planète |
| name | string | Nom de la planète |
| position | number | Position de la planète |
| user_id | number | Identifiant du propriétaire de la planète |
| username | string | Nom du propriétaire de la planète |

_Exemple :_
```json
{
  "id": 341,
  "name": "Xarax",
  "position": 8,
  "user_id": 10,
  "username": "Mister"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Modification du propriétaire d'une planète
Modifie le propriétaire d'une planète.  
La planète ne doit pas appartenir à un autre utilisateur.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
| Paramètre | Type | Description |
| --- | --- | --- |
| user_id | number | Identifiant de l'utilisateur |

_Exemple :_
```json
{
  "user_id": 1
}
```

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 204.

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Planète déjà habitée |
| 422 | Contenu de la requête non valide |
| 500 | Assignation de l'utilisateur a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Récupération des ressources sur une planète
Récupère les ressources d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/resources`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| resources.id | number | Identifiant de la ressource |
| resources.name | string | Nom de la ressource |
| resources.bonus | number | Bonus de ressources pour la planète en fonction de sa position |
| resources.quantity | number | Quantité disponible de la ressource sur la planète |
| resources.last_time_calc | date | Date/heure du dernier calcul de la ressource sur la planète |
| resources.production | number | Nombre de ressources produites par minute sur la planète |

_Exemple :_
```json
{
  "resources": [{
    "id": 1,
    "name": "Métal",
    "bonus": 5,
    "quantity": 500,
    "last_time_calc": "2023-07-05 23:19:03",
    "production": 0
  }, {
    "id": 2,
    "name": "Deutérium",
    "bonus": 20,
    "quantity": 500,
    "last_time_calc": "2023-07-05 23:19:03",
    "production": 0
  }, {
    "id": 3,
    "name": "Energie",
    "bonus": -20,
    "quantity": 500,
    "last_time_calc": "2023-07-05 22:43:33",
    "production": 0
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Mise à jour des ressources sur une planète
Met à jour des ressources d'une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/resources`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| resources.id | number | Identifiant de la ressource |
| resources.name | string | Nom de la ressource |
| resources.bonus | number | Bonus de ressources pour la planète en fonction de sa position |
| resources.quantity | number | Quantité disponible de la ressource sur la planète |
| resources.last_time_calc | date | Date/heure du dernier calcul de la ressource sur la planète |
| resources.production | number | Nombre de ressources produites par minute sur la planète |

_Exemple :_
```json
{
  "resources": [{
    "id": 1,
    "name": "Métal",
    "bonus": 5,
    "quantity": 500,
    "last_time_calc": "2023-07-05 23:19:03",
    "production": 0
  }, {
    "id": 2,
    "name": "Deutérium",
    "bonus": 20,
    "quantity": 500,
    "last_time_calc": "2023-07-05 23:19:03",
    "production": 0
  }, {
    "id": 3,
    "name": "Energie",
    "bonus": -20,
    "quantity": 500,
    "last_time_calc": "2023-07-05 22:43:33",
    "production": 0
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Récupération des structures sur une planète
Récupère les structures d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/structures`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| structures.item_id | string | Identifiant de la structure |
| structures.name | string | Nom de la structure |
| structures.level | number | Niveau de la structure |
| structures.build_time | number | Durée de l'upgrade de la structure en secondes |
| structures.attack_point | number | Points d'attaque de la structure |
| structures.defense_point | number | Points de défense de la structure |
| structures.freight_capacity | number | Capacité de transport de ressources |
| structures.upgrade_in_progress | boolean | Upgrade de la structure en cours |
| structures.end_time_upgrade | date | Date/heure de fin de la construction de la structure |
| structures.costs.resource_id | number | Identifiant de la ressource intervenant dans la construction |
| structures.costs.resource_name | string | Nom de la ressource |
| structures.costs.quantity | number | Nombre de ressources |
| structures.prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de construction |
| structures.prerequisites.required_item_name | string | Nom de l'item pré-requis |
| structures.prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "structures": [{
    "item_id": "BOUCLIER",
    "name": "Bouclier",
    "level": 0,
    "build_time": 60,
    "attack_point": 0,
    "defense_point": 2000,
    "freight_capacity": 0,
    "upgrade_in_progress": false,
    "end_time_upgrade": "2023-06-29 22:53:04",
    "costs": [{
      "resource_id": 1,
      "resource_name": "Métal",
      "quantity": 10000
    }, {
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 5000
    }, {
      "resource_id": 3,
      "resource_name": "Energie",
      "quantity": 1000
    }],
    "prerequisites": [{
      "required_item_id": "TECH_BOUC",
      "required_item_name": "Technologie Bouclier",
      "level": 1
    }]
  }, {
    "item_id": "CANON_IONS",
    "name": "Canon à ions",
    "level": 0,
    "build_time": 40,
    "attack_point": 250,
    "defense_point": 200,
    "freight_capacity": 0,
    "upgrade_in_progress": false,
    "end_time_upgrade": "2023-06-29 22:53:04",
    "costs": [{
      "resource_id": 1,
      "resource_name": "Métal",
      "quantity": 5000
    }, {
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 1000
    }],
    "prerequisites": [{
      "required_item_id": "TECH_IONS",
      "required_item_name": "Technologie Ions",
      "level": 1
    }]
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Lancement de l'upgrade d'une structure sur une planète
Lance l'upgrade d'une structure sur une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/structures/:structure_id/start`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |
| structure_id | string | Identifiant de la structure |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| item_id | string | Identifiant de la structure |
| name | string | Nom de la structure |
| level | number | Niveau de la structure |
| build_time | number | Durée de l'upgrade de la structure en secondes |
| attack_point | number | Points d'attaque de la structure |
| defense_point | number | Points de défense de la structure |
| freight_capacity | number | Capacité de transport de ressources |
| upgrade_in_progress | boolean | Upgrade de la structure en cours |
| end_time_upgrade | date | Date/heure de fin de l'upgrade de la structure |
| costs.resource_id | number | Identifiant de la ressource intervenant dans l'upgrade |
| costs.resource_name | string | Nom de la ressource |
| costs.quantity | number | Nombre de ressources |
| prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de l'upgrade |
| prerequisites.required_item_name | string | Nom de l'item pré-requis |
| prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "item_id": "CENTR_SOL",
  "name": "Centrale solaire",
  "level": 0,
  "build_time": 10,
  "attack_point": 0,
  "defense_point": 0,
  "freight_capacity": 0,
  "upgrade_in_progress": true,
  "end_time_upgrade": "2023-07-06 22:23:34",
  "costs": [{
    "resource_id": 1,
    "resource_name": "Métal",
    "quantity": 150
  }, {
    "resource_id": 2,
    "resource_name": "Deutérium",
    "quantity": 20
  }],
  "prerequisites": []
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Structure non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Ressources insuffisantes |
| 500 | Upgrade en cours |
| 500 | Pré-requis non complétés |
| 500 | Upgrade a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Finalisation de l'upgrade d'une structure sur une planète
Finalise l'upgrade d'une structure sur une planète.  
La structure prendra un niveau supplémentaire.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/structures/:structure_id/finish`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |
| structure_id | string | Identifiant de la structure |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| item_id | string | Identifiant de la structure |
| name | string | Nom de la structure |
| level | number | Niveau de la structure |
| build_time | number | Durée de l'upgrade de la structure en secondes |
| attack_point | number | Points d'attaque de la structure |
| defense_point | number | Points de défense de la structure |
| freight_capacity | number | Capacité de transport de ressources |
| upgrade_in_progress | boolean | Upgrade de la structure en cours |
| end_time_upgrade | date | Date/heure de fin de l'upgrade de la structure |
| costs.resource_id | number | Identifiant de la ressource intervenant dans l'upgrade |
| costs.resource_name | string | Nom de la ressource |
| costs.quantity | number | Nombre de ressources |
| prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de l'upgrade |
| prerequisites.required_item_name | string | Nom de l'item pré-requis |
| prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "item_id": "CENTR_SOL",
  "name": "Centrale solaire",
  "level": 1,
  "build_time": 10,
  "attack_point": 0,
  "defense_point": 0,
  "freight_capacity": 0,
  "upgrade_in_progress": false,
  "end_time_upgrade": "2023-07-06 22:23:34",
  "costs": [{
    "resource_id": 1,
    "resource_name": "Métal",
    "quantity": 150
  }, {
    "resource_id": 2,
    "resource_name": "Deutérium",
    "quantity": 20
  }],
  "prerequisites": []
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Structure non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Pas d'upgrade en cours |
| 500 | Upgrade non terminé |
| 500 | Upgrade a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Récupération des recherches sur une planète
Récupère les recherches d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/researches`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| reasearches.item_id | string | Identifiant de la recherche |
| reasearches.name | string | Nom de la recherche |
| reasearches.level | number | Niveau de la recherche |
| reasearches.build_time | number | Durée de l'upgrade de la recherche en secondes |
| reasearches.attack_point | number | Points d'attaque de la recherche |
| reasearches.defense_point | number | Points de défense de la recherche |
| reasearches.freight_capacity | number | Capacité de transport de ressources |
| reasearches.upgrade_in_progress | boolean | Upgrade de la recherche en cours |
| reasearches.end_time_upgrade | date | Date/heure de fin de l'upgrade de la recherche |
| reasearches.costs.resource_id | number | Identifiant de la ressource intervenant dans l'upgrade |
| reasearches.costs.resource_name | string | Nom de la ressource |
| reasearches.costs.quantity | number | Nombre de ressources |
| reasearches.prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de l'upgrade |
| reasearches.prerequisites.required_item_name | string | Nom de l'item pré-requis |
| reasearches.prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "reasearches": [{
    "item_id": "TECH_ARME",
    "name": "Technologie Armement",
    "level": 0,
    "build_time": 6,
    "attack_point": 0,
    "defense_point": 0,
    "freight_capacity": 0,
    "upgrade_in_progress": false,
    "end_time_upgrade": "2023-06-29 22:53:04",
    "costs": [{
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 500
    }],
    "prerequisites": [{
      "required_item_id": "LABO",
      "required_item_name": "Laboratoire de recherche",
      "level": 1
    }]
  }, {
    "item_id": "TECH_BOUC",
    "name": "Technologie Bouclier",
    "level": 0,
    "build_time": 5,
    "attack_point": 0,
    "defense_point": 0,
    "freight_capacity": 0,
    "upgrade_in_progress": false,
    "end_time_upgrade": "2023-06-29 22:53:04",
    "costs": [{
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 1000
    }],
    "prerequisites": [{
      "required_item_id": "LABO",
      "required_item_name": "Laboratoire de recherche",
      "level": 1
    }, {
      "required_item_id": "TECH_IONS",
      "required_item_name": "Technologie Ions",
      "level": 2
    }, {
      "required_item_id": "TECH_NRJ",
      "required_item_name": "Technologie Energie",
      "level": 8
    }]
  }
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Lancement de l'upgrade d'une recherche sur une planète
Lance l'upgrade d'une recherche sur une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/researches/:research_id/start`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |
| research_id | string | Identifiant de la recherche |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| item_id | string | Identifiant de la recherche |
| name | string | Nom de la recherche |
| level | number | Niveau de la recherche |
| build_time | number | Durée de l'upgrade de la recherche en secondes |
| attack_point | number | Points d'attaque de la recherche |
| defense_point | number | Points de défense de la recherche |
| freight_capacity | number | Capacité de transport de ressources |
| upgrade_in_progress | boolean | Upgrade de la recherche en cours |
| end_time_upgrade | date | Date/heure de fin de l'upgrade de la recherche |
| costs.resource_id | number | Identifiant de la ressource intervenant dans l'upgrade |
| costs.resource_name | string | Nom de la ressource |
| costs.quantity | number | Nombre de ressources |
| prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de l'upgrade |
| prerequisites.required_item_name | string | Nom de l'item pré-requis |
| prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "item_id": "TECH_ARME",
  "name": "Technologie Armement",
  "level": 0,
  "build_time": 6,
  "attack_point": 0,
  "defense_point": 0,
  "freight_capacity": 0,
  "upgrade_in_progress": true,
  "end_time_upgrade": "2023-07-06 23:12:04",
  "costs": [{
    "resource_id": 2,
    "resource_name": "Deutérium",
    "quantity": 500
  }],
  "prerequisites": []
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Recherche non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Ressources insuffisantes |
| 500 | Upgrade en cours |
| 500 | Pré-requis non complétés |
| 500 | Upgrade a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Finalisation de l'upgrade d'une recherche sur une planète
Finalise l'upgrade d'une recherche sur une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/researches/:research_id/finish`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |
| research_id | string | Identifiant de la recherche |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| item_id | string | Identifiant de la recherche |
| name | string | Nom de la recherche |
| level | number | Niveau de la recherche |
| build_time | number | Durée de l'upgrade de la recherche en secondes |
| attack_point | number | Points d'attaque de la recherche |
| defense_point | number | Points de défense de la recherche |
| freight_capacity | number | Capacité de transport de ressources |
| upgrade_in_progress | boolean | Upgrade de la recherche en cours |
| end_time_upgrade | date | Date/heure de fin de l'upgrade de la recherche |
| costs.resource_id | number | Identifiant de la ressource intervenant dans l'upgrade |
| costs.resource_name | string | Nom de la ressource |
| costs.quantity | number | Nombre de ressources |
| prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de l'upgrade |
| prerequisites.required_item_name | string | Nom de l'item pré-requis |
| prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "item_id": "TECH_ARME",
  "name": "Technologie Armement",
  "level": 1,
  "build_time": 6,
  "attack_point": 0,
  "defense_point": 0,
  "freight_capacity": 0,
  "upgrade_in_progress": false,
  "end_time_upgrade": "2023-07-06 23:12:04",
  "costs": [{
    "resource_id": 2,
    "resource_name": "Deutérium",
    "quantity": 500
  }],
  "prerequisites": []
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Recherche non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Pas d'upgrade en cours |
| 500 | Upgrade non terminé |
| 500 | Upgrade a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Récupération des types d'unités sur une planète
Récupère la liste des types d'unités pouvant être créés sur une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/unittypes`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| unit_types.item_id | string | Identifiant de l'item |
| unit_types.name | string | Nom de l'unité |
| unit_types.build_time | number | Durée de construction de l'unité en secondes |
| unit_types.attack_point | number | Points d'attaque de l'unité |
| unit_types.defense_point | number | Points de défense de l'unité |
| unit_types.freight_capacity | number | Capacité de transport de ressources |
| unit_types.costs.resource_id | number | Identifiant de la ressource intervenant dans la construction |
| unit_types.costs.resource_name | string | Nom de la ressource |
| unit_types.costs.quantity | number | Nombre de ressources |
| unit_types.prerequisites.required_item_id | number | Identifiant de l'item identifié comme pré-requis de construction |
| unit_types.prerequisites.required_item_name | string | Nom de l'item pré-requis |
| unit_types.prerequisites.level | number | Niveau de l'item pré-requis |

_Exemple :_
```json
{
  "unit_types": [{
    "item_id": "CHASSEUR",
    "name": "Chasseur",
    "build_time": 20,
    "attack_point": 77,
    "defense_point": 50,
    "freight_capacity": 0,
    "costs": [{
      "resource_id": 1,
      "resource_name": "Métal",
      "quantity": 3000
    }, {
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 500
    }],
    "prerequisites": [{
      "required_item_id": "CHANTIER",
      "required_item_name": "Chantier spatial",
      "level": 1
    }]
  }, {
    "item_id": "COLONIE",
    "name": "Vaisseau de colonisation",
    "build_time": 120,
    "attack_point": 0,
    "defense_point": 50,
    "freight_capacity": 0,
    "costs": [{
      "resource_id": 1,
      "resource_name": "Métal",
      "quantity": 10000
    }, {
      "resource_id": 2,
      "resource_name": "Deutérium",
      "quantity": 10000
    }],
    "prerequisites": [{
      "required_item_id": "CHANTIER",
      "required_item_name": "Chantier spatial",
      "level": 1
    }]
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>


# Récupération des unités sur une planète
Récupère les unités d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/units`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| units.id | number | Identifiant de l'unité |
| units.item_id | string | Identifiant de l'item |
| units.name | string | Nom de l'unité |
| units.attack_point | number | Points d'attaque de l'unité |
| units.defense_point | number | Points de défense de l'unité |
| units.freight_capacity | number | Capacité de transport de ressources |
| units.create_in_progress | boolean | Création de l'unité en cours |
| units.end_time_create | date | Date/heure de fin de création de l'unité |

_Exemple :_
```json
{
  "units": [{
    "id": 1,
    "item_id": "CROISEUR",
    "name": "Croiseur",
    "attack_point": 412,
    "defense_point": 150,
    "freight_capacity": 0,
    "create_in_progress": false,
    "end_time_create": "2023-06-26 22:02:50"
  }, {
    "id": 2,
    "item_id": "CROISEUR",
    "name": "Croiseur",
    "attack_point": 412,
    "defense_point": 150,
    "freight_capacity": 0,
    "create_in_progress": false,
    "end_time_create": "2023-06-26 22:03:44"
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Lancement de la création d'une unité sur une planète
Lance la création d'une unité sur une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`POST /api/planets/:planet_id/units`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
| Paramètre | Type | Description |
| --- | --- | --- |
| item_id | string | Identifiant de l'item |

_Exemple :_
```json
{
  "item_id": "CHASSEUR"
}
```

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'unité |
| item_id | string | Identifiant de l'item |
| name | string | Nom de l'unité |
| attack_point | number | Points d'attaque de l'unité |
| defense_point | number | Points de défense de l'unité |
| freight_capacity | number | Capacité de transport de ressources |
| create_in_progress | boolean | Création de l'unité en cours |
| end_time_create | date | Date/heure de fin de la création de l'unité |

_Exemple :_
```json
{
  "id": 11,
  "item_id": "CHASSEUR",
  "name": "Chasseur",
  "attack_point": 77,
  "defense_point": 53,
  "freight_capacity": 0,
  "create_in_progress": true,
  "end_time_create": "2023-07-08 17:41:32"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Unité non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Ressources insuffisantes |
| 500 | Pré-requis non complétés |
| 500 | Création de l'unité a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Finalisation de la création d'une unité sur une planète
Finalise la création d'une unité sur une planète.

## Authentification
L'utilisateur doit être connecté.

## URL
`PUT /api/planets/:planet_id/units/:unit_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |
| unit_id | number | Identifiant de l'unité |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'unité |
| item_id | string | Identifiant de l'item |
| name | string | Nom de l'unité |
| attack_point | number | Points d'attaque de l'unité |
| defense_point | number | Points de défense de l'unité |
| freight_capacity | number | Capacité de transport de ressources |
| create_in_progress | boolean | Création de l'unité en cours |
| end_time_create | date | Date/heure de fin de la création de l'unité |

_Exemple :_
```json
{
  "id": 11,
  "item_id": "CHASSEUR",
  "name": "Chasseur",
  "attack_point": 77,
  "defense_point": 53,
  "freight_capacity": 0,
  "create_in_progress": false,
  "end_time_create": "2023-07-08 17:41:32"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 404 | Unité non trouvée |
| 500 | Unité déjà créée |
| 500 | Création non terminée |
| 500 | Création de l'unité a échoué |
| 500 | Erreur interne du serveur |

<br/>

# Récupération des combats d'une planète
Récupère la liste des combats d'une planète.

## Authentification
N/A

## URL
`GET /api/planets/:planet_id/fights`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| fights.id | number | Identifiant du combat |
| fights.time_fight | date | Date/heure du combat |
| fights.result | string | Résultat du combat (WIN, LOSE, DRAW) |
| fights.attack_planet | number | Identifiant de la planète attaquante |
| fights.defense_planet | number | Identifiant de la planète attaquée |
| fights.attack_units.item_id | string | Identifiant de l'unité attaquante |
| fights.attack_units.name | string | Nom de l'unité attaquante |
| fights.attack_units.quantity | number | Quantité de l'unité attaquante |
| fights.defense_units.item_id | string | Identifiant de l'unité attaquée |
| fights.defense_units.name | string | Nom de l'unité attaquée |
| fights.defense_units.quantity | number | Quantité de l'unité attaquée |
| fights.defense_structures.item_id | string | Identifiant de la structure attaquée |
| fights.defense_structures.name | string | Nom de la structure attaquée |
| fights.defense_structures.quantity | number | Quantité de la structure attaquée |
| fights.acquired_resources.id | number | Identifiant de la ressource gagnée |
| fights.acquired_resources.name | string | Nom de la ressource gagnée |
| fights.acquired_resources.quantity | number | Nombre de ressources gagnées |

_Exemple :_
```json
{
  "fights": [{
    "id": 7,
    "time_fight": "2023-06-26 23:11:54",
    "result": "WIN",
    "attack_planet": 1,
    "defense_planet": 2,
    "attack_units": [{
      "item_id": "CROISEUR",
      "name": "Croiseur",
      "quantity": 7
    }, {
      "item_id": "TRANSP",
      "name": "Transporteur",
      "quantity": 1
    }],
    "defense_units": [{
      "item_id": "CHASSEUR",
      "name": "Chasseur",
      "quantity": 1
    }],
    "defense_structures": [{
      "item_id": "BOUCLIER",
      "name": "Bouclier",
      "quantity": 1
    }],
    "acquired_resources": [{
      "id": 1,
      "name": "Métal",
      "quantity": 10000
    }, {
      "id": 2,
      "name": "Deutérium",
      "quantity": 90000
    }, {
      "id": 3,
      "name": "Energie",
      "quantity": 0
    }]
  }]
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Planète non trouvée |
| 500 | Erreur interne du serveur |

<br/>

# Lancement d'un combat entre deux planètes
Lance un combat entre deux planètes.

## Authentification
N/A

## URL
`POST /api/planets/:planet_id/fights`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| planet_id | number | Identifiant de la planète |

### Body
| Paramètre | Type | Description |
| --- | --- | --- |
| defense_planet | string | Identifiant de la planète attaquée |
| attack_units | number[] | Liste des identifiants des unités attaquantes |

_Exemple :_
```json
{
  "defense_planet": 2,
  "attack_units": [1, 2, 5, 6, 7, 8]
}
```

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant du combat |
| time_fight | date | Date/heure du combat |
| result | string | Résultat du combat (WIN, LOSE, DRAW) |
| attack_planet | number | Identifiant de la planète attaquante |
| defense_planet | number | Identifiant de la planète attaquée |
| attack_units.item_id | string | Identifiant de l'unité attaquante |
| attack_units.name | string | Nom de l'unité attaquante |
| attack_units.quantity | number | Quantité de l'unité attaquante |
| defense_units.item_id | string | Identifiant de l'unité attaquée |
| defense_units.name | string | Nom de l'unité attaquée |
| defense_units.quantity | number | Quantité de l'unité attaquée |
| defense_structures.item_id | string | Identifiant de la structure attaquée |
| defense_structures.name | string | Nom de la structure attaquée |
| defense_structures.quantity | number | Quantité de la structure attaquée |
| acquired_resources.id | number | Identifiant de la ressource gagnée |
| acquired_resources.name | string | Nom de la ressource gagnée |
| acquired_resources.quantity | number | Nombre de ressources gagnées |

_Exemple :_
```json
{
  "id": 31,
  "time_fight": "2023-07-08 23:18:48",
  "result": "DRAW",
  "attack_planet": 1,
  "defense_planet": 2,
  "attack_units": [{
    "item_id": "CROISEUR",
    "name": "Croiseur",
    "quantity": 6
  }],
  "defense_units": [{
    "item_id": "CHASSEUR",
    "name": "Chasseur",
    "quantity": 1
  }],
  "defense_structures": [{
    "item_id": "BOUCLIER",
    "name": "Bouclier",
    "quantity": 1
  }],
  "acquired_resources": []
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 401 | Accès non autorisé |
| 404 | Planète non trouvée |
| 422 | Contenu de la requête non valide |
| 500 | Impossible d'attaquer une planète sans propriétaire |
| 500 | Impossible d'attaquer une planète dont vous êtes le propriétaire |
| 500 | Création du combat a échoué |
| 500 | Erreur interne du serveur |

<br/>