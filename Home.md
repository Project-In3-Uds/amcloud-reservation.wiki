# Documentation du service `amcloud-reservation`

Ce document décrit l’architecture, les composants principaux et les points d’extension du service **amcloud-reservation** de la plateforme amcloud-platform.

---

## 1. Présentation générale

`amcloud-reservation` est un microservice Java Spring Boot dédié à la gestion des réservations au sein de la plateforme.  
Il expose une API REST pour la création, la consultation et la gestion des réservations, et s’interface avec une base de données relationnelle.

---

## 2. Structure du projet

```
backend/
├── .mvn/wrapper/
│   └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/cm/amcloud/platform/reservation/
│   │   │   ├── config/
│   │   │   │   ├── ReservationConfig.java
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── ReservationController.java
│   │   │   ├── dto/
│   │   │   │   └── ReservationDTO.java
│   │   │   ├── model/
│   │   │   │   └── Reservation.java
│   │   │   ├── repository/
│   │   │   │   └── ReservationRepository.java
│   │   │   ├── security/
│   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   └── JwtUtil.java
│   │   │   ├── service/
│   │   │   │   └── ReservationService.java
│   │   │   └── ReservationApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application.yml
│   │       ├── data.sql
│   │       └── schema.sql
│   └── test/
│       └── java/cm/amcloud/platform/reservation/
│           └── ReservationApplicationTests.java
```

---

## 3. Description des principaux dossiers/fichiers

### **config/**
- `ReservationConfig.java` : Configuration générale du module de réservation.
- `SecurityConfig.java` : Configuration de la sécurité (authentification, autorisations, etc.).

### **controller/**
- `ReservationController.java` : Expose les endpoints REST pour gérer les réservations (CRUD, etc.).

### **dto/**
- `ReservationDTO.java` : Data Transfer Object : structure de données pour les échanges API.

### **model/**
- `Reservation.java` : Entité de base représentant une réservation.

### **repository/**
- `ReservationRepository.java` : Interface Spring Data JPA pour l’accès à la base de données.

### **security/**
- `JwtAuthenticationFilter.java` : Filtre pour l’authentification JWT des requêtes.
- `JwtUtil.java` : Utilitaires pour la gestion et la validation des tokens JWT.

### **service/**
- `ReservationService.java` : Logique métier liée aux réservations.

### **ReservationApplication.java**
- Classe principale contenant le point d’entrée `main()` du service.

### **resources/**
- `application.properties` / `application.yml` : Configuration Spring Boot (sources de données, ports, etc.).
- `schema.sql` : Schéma de la base de données à initialiser.
- `data.sql` : Données d’initialisation pour la base (données exemples, tests…).

### **test/**
- `ReservationApplicationTests.java` : Tests unitaires et d’intégration du service.

---

## 4. Points d’extension & personnalisation

- **Sécurité** : S’appuie sur JWT, personnalisable via `SecurityConfig.java` et `JwtUtil.java`.
- **Configuration** : Peut être adaptée dans `application.yml` ou via un Config Server centralisé.
- **Accès DB** : Utilise Spring Data JPA, possibilité d’ajouter des requêtes personnalisées dans `ReservationRepository.java`.
- **Tests** : Étendez la couverture de tests dans `test/java/cm/amcloud/platform/reservation/`.

---

## 5. Lancement local

1. **Configurer les variables d’environnement** (voir [[Environnements (.env)]] ou `application.yml`).
2. **Compiler et lancer** :
   ```bash
   cd backend
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```
3. **Tester l’API** via Postman, cURL ou les fichiers de test dans `resClienttest/reservation/`.

---

## 6. Bonnes pratiques

- Garder le code documenté et factorisé.
- Séparer le DTO du modèle d’entité pour une API claire et évolutive.
- Sécuriser les endpoints sensibles.
- Versionner votre schéma et vos données d’exemple.

---

## Pour aller plus loin

- [[Architecture Générale]]
- [[Guide de Démarrage Rapide]]
- [[Docker]]
- [[Déploiement avec Docker Compose]]

---

_N’hésitez pas à compléter cette documentation avec des exemples d’API, de payloads, ou des cas d’usage spécifiques._