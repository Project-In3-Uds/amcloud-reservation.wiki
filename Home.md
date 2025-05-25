# Structure du projet amcloud-reservation — Backend & Frontend

Cette page décrit la structure proposée pour le service `amcloud-reservation`, adaptée à l’arrivée d’un dossier et fichier(s) pour le **frontend** en plus du backend existant.

---

## Structure recommandée

```
amcloud-reservation/
├── backend/
│   ├── .mvn/wrapper/
│   │   └── maven-wrapper.properties
│   ├── src/
│   │   ├── main/java/cm/amcloud/platform/reservation/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── security/
│   │   │   ├── service/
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

## Explications

- **backend/** : Contient l’intégralité de l’application Spring Boot (code, configuration, tests, etc.).
- **frontend/** : Nouveau dossier, dédié à l’application web cliente (ex : React, Angular, Vue…)
  - **package.json** : Dépendances et scripts du projet frontend.
  - **public/** et **src/** : Structure classique d’un projet frontend moderne.
- **README.md** (à la racine et/ou dans chaque dossier) : Documentation d’utilisation, d’installation, de spécificités.

---

## Avantages de cette organisation

- **Séparation claire** entre back-end et front-end.
- Facilité de développement en équipe (backend/frontend).
- Déploiement indépendant ou conjoint (monorepo).
- Extensible si de nouveaux modules arrivent (mobile, lib partagée, etc.).

---

## Conseils

- Ajoutez un README spécifique dans le dossier `frontend/` pour la documentation technique (installation, build, commandes).
- Veillez à synchroniser les API entre backend et frontend.
- Gérez les variables d’environnement frontend dans un fichier `.env` propre au dossier `frontend/` si besoin.

---

_N’hésitez pas à adapter cette structure selon les frameworks ou besoins spécifiques de votre équipe._