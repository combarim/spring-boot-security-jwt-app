# Exemple d'Authentification JWT avec Spring Boot

Ce projet est une simple démonstration de la mise en œuvre de l'authentification et de l'autorisation basées sur JWT dans une application Spring Boot. Il fournit une API REST sécurisée où certains points d'accès (endpoints) sont publics et d'autres sont protégés, nécessitant un JSON Web Token (JWT) valide.

Pour des raisons de simplicité, cet exemple utilise une base de données en mémoire (`in-memory`) avec deux utilisateurs prédéfinis et ne configure pas de `PasswordEncoder`. Dans une application réelle, il est recommandé d'utiliser une source de données persistante (comme une base de données) et de toujours encoder les mots de passe.

## Fonctionnalités

- API REST sécurisée avec Spring Security.
- Génération de JWT après une authentification réussie.
- Authentification de type `Bearer` (HTTP Bearer) pour la validation des JWT sur les points d'accès protégés.
- Gestion des utilisateurs en mémoire avec accès basé sur les rôles.

## Technologies Utilisées

- Java 21
- Spring Boot
- Spring Security
- Maven
- JJWT (Bibliothèque JWT pour Java)

## Démarrage Rapide

### Prérequis

- Kit de développement Java (JDK) 21 ou supérieur.
- Apache Maven.

### Lancement de l'Application

1.  **Clonez le dépôt :**
    ```bash
    git clone <url-du-depot>
    cd spring-boot-security-jwt-app
    ```

2.  **Exécutez l'application avec Maven :**
    ```bash
    ./mvnw spring-boot:run
    ```

L'application démarrera sur `http://localhost:8080`.

## Points d'Accès de l'API (Endpoints)

L'API est préfixée par `/api`.

### Point d'Accès Public

#### `POST /api/auth/login`

Authentifie un utilisateur et retourne un JWT si les informations d'identification sont valides.

**Corps de la requête (Request Body) :**

```json
{
    "username": "user",
    "password": "user"
}
```

**Exemple avec `curl` :**

```bash
curl -X POST http://localhost:8080/api/auth/login \
-H "Content-Type: application/json" \
-d '{"username": "user", "password": "user"}'
```

**Réponse en cas de succès :**

La réponse contiendra le JWT.

```json
{
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyIiwicm9sZXMiOlsiUk9MRV9VU0VSIl0sImlhdCI6MTcwOTIzNTIzMiwiZXhwIjoxNzA5MjM4ODMyfQ.xxxxxxxx"
}
```

**Capture d'écran :**

![Login](doc/login.png)

### Point d'Accès Protégé

#### `GET /api/hello`

Un point d'accès simple pour tester l'accès avec un JWT valide. Pour y accéder, vous devez inclure le JWT dans l'en-tête `Authorization` en tant que `Bearer token`.

**Exemple avec `curl` :**

Remplacez `VOTRE_TOKEN_JWT` par le token obtenu lors de la connexion.

```bash
curl -X GET http://localhost:8080/api/hello \
-H "Authorization: Bearer VOTRE_TOKEN_JWT"
```

**Réponse en cas de succès :**

```json
{
    "message": "Bonjour, endpoint protégé OK "
}
```

**Capture d'écran :**

![Protected Endpoint](doc/access_protected_endpoint.png)

## Utilisateurs en Mémoire

L'application est pré-configurée avec les deux utilisateurs suivants à des fins de démonstration :

-   **Nom d'utilisateur :** `user`
    -   **Mot de passe :** `user`
    -   **Rôle :** `USER`

-   **Nom d'utilisateur :** `admin`
    -   **Mot de passe :** `admin`
    -   **Rôle :** `ADMIN`