# amcloud-reservation

Bienvenue sur le dépôt **amcloud-reservation** de la plateforme amcloud-platform.

Cette page d’accueil présente la structure complète du projet prenant en compte le backend (Spring Boot) et le frontend (ex : React, Angular…), avec une vue claire pour faciliter la prise en main et la contribution.

---

## 📦 Structure du projet

```
amcloud-reservation/
├── backend/
│   ├── .mvn/wrapper/
│   │   └── maven-wrapper.properties
│   ├── src/
│   │   ├── main/java/cm/amcloud/platform/reservation/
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
├── frontend/
│   ├── package.json
│   ├── README.md
│   ├── public/
│   └── src/
│       ├── App.js
│       ├── index.js
│       └── ... (autres composants, services, styles, etc.)
└── README.md
```

---

## 🖥️ Description des dossiers

- **backend/**  
  Application Spring Boot (gestion des réservations, API REST, sécurité JWT, accès BD, configuration…).
  - **config/** : Configurations globales et de sécurité
  - **controller/** : Endpoints REST
  - **dto/** : Objets de transfert de données
  - **model/** : Entités JPA
  - **repository/** : Accès base de données
  - **security/** : Authentification & gestion JWT
  - **service/** : Logique métier
  - **resources/** : Fichiers de config, schéma et données

- **frontend/**  
  Application web cliente (ex : React, Angular, Vue…) permettant d’interagir avec l’API de réservation.
  - **src/** : Code source de l’application
  - **public/** : Fichiers statiques
  - **package.json** : Dépendances et scripts du frontend

---

## 🚀 Guide de démarrage rapide

### 1. Prérequis

- Java 17, Maven, Docker, Node.js et npm (pour le frontend)

### 2. Backend

```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```

### 3. Frontend

```bash
cd frontend
npm install
npm start
```

### 4. Docker (optionnel)

Pour lancer toute la stack (backend + frontend) via Docker Compose :

```bash
docker-compose up --build
```

---

## ✨ Recommandations

- Documentez toute modification dans le README de chaque dossier.
- Synchronisez les modèles et endpoints entre backend et frontend.
- Utilisez des variables d’environnement pour chaque partie (voir les fichiers `.env`).
- Maintenez une séparation claire du code pour faciliter les évolutions.

---

## 📚 Ressources complémentaires

- [[Backend]]
- [[Frontend]]
- [[Guide de Démarrage Rapide – Plateforme]](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)
- [[Architecture Générale – Plateforme]](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Architecture-G%C3%A9n%C3%A9rale)

---

_N’hésitez pas à adapter cette structure ou enrichir la documentation selon vos besoins spécifiques._