# Configuration Repository - Microservices

Ce repository contient toutes les configurations centralisées pour l'architecture microservices.

## Structure

```
config-repo/
├── application.properties              # Configuration COMMUNE à tous les services
├── application-dev.properties          # Configuration commune DÉVELOPPEMENT
├── application-rec.properties          # Configuration commune RECETTE
├── application-prod.properties         # Configuration commune PRODUCTION
│
├── product-service-dev.properties      # Product Service - DEV
├── product-service-rec.properties      # Product Service - REC
├── product-service-prod.properties     # Product Service - PROD
│
├── order-service-dev.properties        # Order Service - DEV (à créer)
├── order-service-rec.properties        # Order Service - REC (à créer)
├── order-service-prod.properties       # Order Service - PROD (à créer)
│
└── api-gateway.properties              # API Gateway (à créer)
```

## Environnements

### DEV (Développement)
- Base de données : H2 en mémoire
- Logging : DEBUG (détaillé)
- Console H2 : Activée
- Actuator : Tous les endpoints exposés
- JPA ddl-auto : create-drop

### REC (Recette)
- Base de données : PostgreSQL (recette)
- Logging : INFO
- Console H2 : Désactivée
- Actuator : Endpoints limités
- JPA ddl-auto : update

### PROD (Production)
- Base de données : PostgreSQL (production)
- Logging : WARN (minimal)
- Console H2 : Désactivée
- Actuator : Endpoints minimaux (sécurité)
- JPA ddl-auto : validate
- Optimisations de performance activées

## Accès

Le Config Server expose ces configurations via :

```
http://localhost:8888/{application}/{profile}
```

Exemples :
- `http://localhost:8888/application/dev`
- `http://localhost:8888/product-service/prod`
- `http://localhost:8888/order-service/rec`

## Modification de configuration

1. Modifier le fichier concerné
2. Commiter : `git commit -am "Description du changement"`
3. Pousser : `git push origin main`
4. Rafraîchir le microservice : `curl -X POST http://localhost:XXXX/actuator/refresh`

## Conventions de nommage

- **application.properties** : Configuration pour TOUS les services
- **application-{profile}.properties** : Configuration commune pour un environnement
- **{service-name}-{profile}.properties** : Configuration spécifique à un service et environnement

## Variables d'environnement

Utilisez `${VAR_NAME}` pour référencer des variables d'environnement :

```properties
spring.datasource.password=${DB_PASSWORD}
server.port=${PORT:8080}
```

## Secrets

⚠️ **NE JAMAIS** commiter de secrets en clair !

Utilisez :
1. Variables d'environnement : `${DB_PASSWORD}`
2. Chiffrement Spring Cloud Config : `{cipher}ABC123...`
3. Vault / AWS Secrets Manager

## Pour pousser vers GitHub

```bash
git remote add origin https://github.com/VOTRE-USERNAME/microservices-config.git
git branch -M main
git push -u origin main
```

## Auteurs

Projet d'apprentissage Spring Cloud Config
