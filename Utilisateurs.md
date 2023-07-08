# Inscription d'un utilisateur
Crée un utilisateur basé sur les paramètres fournis.

## Authentification
N/A

## URL
`POST /api/users/register`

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

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

_Exemple :_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 422 | Contenu de la requête non valide |
| 500 | Erreur interne du serveur |

<br/>

# Connexion d'un utilisateur
Connecte un utilisateur basé sur les paramètres fournis.  
Une fois la connexion effectuée, une session est créée pour l'utilisateur.

## Authentification
Si l'utilisateur a déjà une session en cours, la connexion est automatiquement validée.

## URL
`POST /api/users/login`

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

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

_Exemple :_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Connexion a échoué |
| 422 | Contenu de la requête non valide |
| 500 | Erreur interne du serveur |

<br/>

# Déconnexion d'un utilisateur
Déconnecte un utilisateur basé sur la session en cours.  

## Authentification
N/A

## URL
`POST /api/users/logout`

## Requête
### Paramètres d'URL
N/A

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 204.

<br/>

# Récupération d'une liste d'utilisateurs
Récupère les informations de tous les utilisateurs.

## Authentification
N/A

## URL
`GET /api/users`

## Requête
### Paramètres d'URL
N/A

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| users.id | number | Identifiant de l'utilisateur |
| users.name | string | Nom de l'utilisateur |
| users.mail_address | string | Adresse mail de l'utilisateur |

_Exemple :_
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

## Liste des erreurs
| Code | Message |
| --- | --- |
| 500 | Erreur interne du serveur |

<br/>

# Récupération d'un utilisateur
Récupère les informations d'un utilisateur.

## Authentification
N/A

## URL
`GET /api/users/:user_id`

## Requête
### Paramètres d'URL
| Paramètre | Type | Description |
| --- | --- | --- |
| user_id | number | Identifiant de l'utilisateur |

### Body
N/A

## Réponse
Si tout se passe bien, une réponse est envoyée avec le code 200.

| Paramètre | Type | Description |
| --- | --- | --- |
| id | number | Identifiant de l'utilisateur |
| name | string | Nom de l'utilisateur |
| mail_address | string | Adresse mail de l'utilisateur |

_Exemple :_
```json
{
  "id": "23",
  "name": "Test",
  "mail_address": "mail@example.fr"
}
```

## Liste des erreurs
| Code | Message |
| --- | --- |
| 404 | Utilisateur non trouvé |
| 500 | Erreur interne du serveur |