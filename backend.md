# Documentation Backend — amcloud-reservation

Ce dossier contient l’intégralité du backend du service **amcloud-reservation** basé sur Spring Boot.  
Il gère la logique métier, l’API REST, la sécurité et la persistance des réservations.

---

## 📁 Structure du backend

```
backend/
├── .mvn/wrapper/
│   └── maven-wrapper.properties
├── src/
│   ├── main/java/cm/amcloud/platform/reservation/
│   │   ├── config/
│   │   │   ├── ReservationConfig.java
│   │   │   └── SecurityConfig.java
│   │   ├── controller/
│   │   │   └── ReservationController.java
│   │   ├── dto/
│   │   │   └── ReservationDTO.java
│   │   ├── model/
│   │   │   └── Reservation.java
│   │   ├── repository/
│   │   │   └── ReservationRepository.java
│   │   ├── security/
│   │   │   ├── JwtAuthenticationFilter.java
│   │   │   └── JwtUtil.java
│   │   ├── service/
│   │   │   └── ReservationService.java
│   │   └── ReservationApplication.java
│   └── resources/
│       ├── application.properties
│       ├── application.yml
│       ├── data.sql
│       └── schema.sql
└── test/
    └── java/cm/amcloud/platform/reservation/
        └── ReservationApplicationTests.java
```

---

## 🧩 Description des principaux dossiers/fichiers

- **config/**  
  Paramétrage global et sécurité de l’application.
- **controller/**  
  Endpoints REST pour les opérations sur les réservations.
- **dto/**  
  Objets de transfert pour les échanges entre client, service et base.
- **model/**  
  Entités de base de données (JPA).
- **repository/**  
  Interfaces Spring Data pour l’accès aux données.
- **security/**  
  Gestion de l’authentification JWT et des filtres de sécurité.
- **service/**  
  Logique métier : création, gestion et validation des réservations.
- **resources/**  
  Fichiers de configuration Spring, schéma et données de base.
- **test/**  
  Tests unitaires et d’intégration.

---

## ⚙️ Lancement local

1. **Prérequis** : Java 17, Maven, une base de données compatible (ex: PostgreSQL).
2. **Configurer** les variables dans `application.yml` ou `application.properties`.
3. **Compilation & exécution :**
   ```bash
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```
4. **Tests :**
   ```bash
   ./mvnw test
   ```

---

## 🔒 Sécurité

- Authentification via JWT (`JwtAuthenticationFilter.java`, `JwtUtil.java`).
- Configuration des droits dans `SecurityConfig.java`.
- Possibilité d’adapter la sécurité selon vos besoins (CORS, rôles…).

---

## 📚 Ressources complémentaires

- [Guide de Démarrage Rapide](../README.md)
- [Documentation Frontend](../frontend/README.md)
- [Architecture Générale — Plateforme](../../docs/Architecture%20G%C3%A9n%C3%A9rale.md)

---

_N’hésitez pas à enrichir ce README avec des exemples d’API, des cas d’usage ou des instructions spécifiques._