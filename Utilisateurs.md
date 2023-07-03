# Inscription d'un utilisateur
Crée un utilisateur basé sur les paramètres fournis.

<br/>

## Authentification
N/A

<br/>

## URL
`POST /api/users/register`

<br/>

## Requête
### Paramètres d'URL
N/A

### Body
| Paramètre | Type | Description | Requis/Optionnel |
| --- | --- | --- | --- |
| name | string | Nom de l'utilisateur | Requis |
| password | string | Mot de passe | Requis |
| mail_address | string | Adresse mail de l'utilisateur | Requis |


### _Exemple de requête_
```json
{
  "name": "Test",
  "password": "5gf9d46f51sefDfZF",
  "mail_address": "mail@example.fr"
}
```

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

#### _Exemple de réponse_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
}
```

<br/>

### Code 422
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| error | string | Message d'erreur |

#### _Exemple de réponse_
```json
{
  "error": "Contenu de la requête non valide"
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
  "error": "Inscription a échoué"
}
```

<br/>

# Connexion d'un utilisateur
Connecte un utilisateur basé sur les paramètres fournis.  
Une fois la connexion effectuée, une session est créée pour l'utilisateur.

<br/>

## Authentification
Si l'utilisateur a déjà une session en cours, la connexion est automatiquement validée.

<br/>

## URL
`POST /api/users/login`

<br/>

## Requête
### Paramètres d'URL
N/A

### Body
| Paramètre | Type | Description | Requis/Optionnel |
| --- | --- | --- | --- |
| mail_address | string | Adresse mail de l'utilisateur | Requis |
| password | string | Mot de passe | Requis |


### _Exemple de requête_
```json
{
  "mail_address": "mail@example.fr",
  "password": "5gf9d46f51sefDfZF"
}
```

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

#### _Exemple de réponse_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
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
  "error": "Connexion a échoué"
}
```

<br/>

### Code 422
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| error | string | Message d'erreur |

#### _Exemple de réponse_
```json
{
  "error": "Contenu de la requête non valide"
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

<br/>

# Déconnexion d'un utilisateur
Déconnecte un utilisateur basé sur la session en cours.  

<br/>

## Authentification
N/A

<br/>

## URL
`POST /api/users/logout`

<br/>

## Requête
### Paramètres d'URL
N/A

### Body
N/A

<br/>

## Réponses
### Code 204
#### Paramètres de réponse
N/A

<br/>

# Récupération d'une liste d'utilisateurs
Récupère les informations de tous les utilisateurs.

<br/>

## Authentification
N/A

<br/>

## URL
`GET /api/users`

<br/>

## Requête
### Paramètres d'URL
N/A

### Body
N/A

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| users.id | number | Identifiant de l'utilisateur |
| users.name | string | Nom de l'utilisateur |
| users.mail_address | string | Adresse mail de l'utilisateur |

#### _Exemple de réponse_
```json
{
  "users" : [
    {
      "id": "1",
      "name": "Test1",
      "mail_address": "mail_test1@example.fr"
    },
    {
      "id": "2",
      "name": "Test2",
      "mail_address": "mail_test2@example.fr"
    }
  ]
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

<br/>


# Récupération d'un utilisateur
Récupère les informations d'un utilisateur.

<br/>

## Authentification
N/A

<br/>

## URL
`GET /api/users/:user_id`

<br/>

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| user_id | number | Identifiant de l'utilisateur |

### Body
N/A

<br/>

## Réponses
### Code 200
#### Paramètres de réponse
| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

#### _Exemple de réponse_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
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
  "error": "Utilisateur non trouvé"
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