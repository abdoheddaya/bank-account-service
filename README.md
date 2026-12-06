# bank-account-service

Service de comptes bancaires exposant des API REST et GraphQL.

Dépôt : [abdoheddaya/bank-account-service](https://github.com/abdoheddaya/bank-account-service).

Ce dépôt reprend un projet existant avec autorisation. Les nouveaux commits décrivent l'import de cette version et sa documentation ; ils ne revendiquent pas la création du code d'origine. Les anciens commits et leurs auteurs sont conservés dans [la branche d'archive](https://github.com/abdoheddaya/bank-account-service/tree/archive/history-before-import-20261206215103). Voir [PROVENANCE.md](PROVENANCE.md).

## Prérequis et exécution

- JDK 21 recommandé ; les versions Java déclarées dans chaque pom.xml restent inchangées.
- Maven Wrapper fourni dans chaque service (pas besoin de Maven global).
- Docker Compose pour les dépendances lorsque le dépôt fournit un fichier compose.

La configuration locale utilise H2. Lancer Spring Boot, puis consulter les endpoints décrits ci-dessous.

Exécuter chaque service dans un terminal distinct, depuis son propre dossier :

```sh
# .
# Depuis la racine
# Windows : .\mvnw.cmd test
./mvnw test
./mvnw spring-boot:run
# Après arrêt du service, revenir à la racine avant de choisir un autre service.
```

## Droits et limites

Aucune licence de projet n'est fournie dans le dépôt source inspecté. Cette adaptation est publiée sur la base de l'autorisation de reprise, modification et publication déclarée par le responsable de ce dépôt. Elle n'ajoute aucune licence ni autorisation générale de réutilisation. Les avis de tiers restent applicables.

Les captures historiques ont été retirées de cette version pour ne pas republier de données personnelles ni de secrets de démonstration. Elles restent présentes dans l'historique archivé ; tout identifiant réel qui y aurait figuré doit être révoqué ou renouvelé.

Les identifiants et mots de passe de démonstration ne conviennent pas à la production. Le changement des espaces de noms Java peut rendre incompatibles d'anciens événements Axon sérialisés : utiliser un environnement de démonstration neuf ou prévoir une migration explicite, sans effacer les données existantes.

## Documentation technique conservée

# Bank Accounts Microservice (Spring Boot)

A microservice for managing bank accounts and customers, built with **Spring Boot**. It exposes the same business layer through three APIs: a classic **REST** web service (documented with **Swagger**), **Spring Data REST** (with projections), and **GraphQL**.

This project follows the approach shown in these videos:
- Bank accounts microservice: https://www.youtube.com/watch?v=2-qIoZcvhAw
- GraphQL integration: https://www.youtube.com/watch?v=FsdR09jlqaE

---

## Table of Contents

1. [Technologies](#technologies)
2. [Project Architecture](#project-architecture)
3. [Work Done](#work-done)
    - [1. Project setup](#1-project-setup)
    - [2. JPA entities](#2-jpa-entities)
    - [3. Repository layer and DAO tests](#3-repository-layer-and-dao-tests)
    - [4. RESTful web service](#4-restful-web-service)
    - [5. Swagger documentation](#5-swagger-documentation)
    - [6. Spring Data REST and projections](#6-spring-data-rest-and-projections)
    - [7. DTOs and mappers](#7-dtos-and-mappers)
    - [8. Service layer](#8-service-layer)
    - [9. Exception handling](#9-exception-handling)
    - [10. GraphQL web service](#10-graphql-web-service)
5. [Author](#author)

## Technologies

- Java 17+
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database (in-memory)
- Lombok
- Springdoc OpenAPI / Swagger UI
- Spring Data REST
- Spring for GraphQL
- Postman (REST client for testing)

## Project Architecture

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*


Useful URLs (default port `8081`):

| Tool | URL                                    |
|------|----------------------------------------|
| REST API | http://localhost:8081/api/bankAccounts |
| Swagger UI | http://localhost:8081/swagger-ui.html  |
| H2 Console | http://localhost:8081/h2-console       |
| GraphiQL | http://localhost:8081/graphiql         |

## Work Done

### 1. Project setup

Created a Spring Boot project with the following dependencies: **Web, Spring Data JPA, H2, Lombok**.

### 2. JPA entities

Created the JPA entity `BankAccount` (account), then the `Customer` entity linked to accounts.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

### 3. Repository layer and DAO tests

Created the `BankAccountRepository` and `CustomerRepository` interface based on Spring Data JPA and tested the DAO layer.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
### 4. RESTful web service

Created the REST controller that manages accounts (list, find by id, create, update, delete) and tested it.

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

### 5. Swagger documentation

Generated and tested the Swagger documentation of the REST API.

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

### 6. Spring Data REST and projections

Exposed a RESTful API with Spring Data REST, using projections to control which fields are returned.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
### 7. DTOs and mappers

Created the DTOs and the mappers to convert between entities and DTOs, so entities are never exposed directly by the API.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
### 8. Service layer

Created the business service layer of the microservice, used by both the REST and GraphQL controllers.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
### 9. Exception handling

Added a global exception handler to return clear error responses.
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

### 10. GraphQL web service

Integrated GraphQL into the microservice: schema definition, queries, and mutations.

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*


**Accounts list**
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*
**Mutation**

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

**find Account by id**
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*


**delete Account**
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

**Customers**
*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

**Customers manipulation with GraphQL**

*Capture historique omise : elle peut contenir des identifiants, des données personnelles ou des espaces de noms obsolètes. Voir le code et les exemples textuels.*

## Contexte pédagogique
- **Academic year:** _2026/2027_
