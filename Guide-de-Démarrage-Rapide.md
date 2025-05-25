# Guide de Démarrage Rapide — Backend amcloud-reservation

Ce guide vous permet d’installer, configurer et lancer rapidement le backend du service **amcloud-reservation**.

---

## 1. Prérequis

- [Java 17+](https://adoptium.net/)
- [Maven](https://maven.apache.org/)
- [Docker](https://www.docker.com/) (optionnel, pour base de données ou build Docker)

---

## 2. Installation des dépendances

Aucune installation particulière si vous utilisez Maven Wrapper inclus (`./mvnw`).  
Sinon, installez Maven sur votre machine.

---

## 3. Configuration

- Modifiez les fichiers `src/main/resources/application.properties` ou `application.yml` pour adapter la configuration (base de données, port, sécurité…).
- Pour un environnement local, vérifiez les fichiers `schema.sql` et `data.sql` pour initialiser la base.

---

## 4. Lancement du backend

```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```
L’application démarre généralement sur [http://localhost:8084](http://localhost:8084).

---

## 5. Base de données (optionnel)

- Si besoin, lancez un conteneur Postgres en local :

  ```bash
  docker run --name amcloud-postgres -e POSTGRES_DB=amcloud -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -p 5432:5432 -d postgres:15
  ```

- Vérifiez la cohérence avec la configuration du backend (`application.properties` ou `application.yml`).

---

## 6. Exécution des tests

```bash
./mvnw test
```

---

## 7. Construction d’une image Docker (optionnel)

```bash
./mvnw clean package
docker build -t amcloud-reservation-backend .
```

---

## 8. Accès à l’API

- Consultez la documentation de l’API ou utilisez Postman/cURL sur les endpoints exposés (ex : `/api/reservations`).
- Les endpoints nécessitent souvent un token JWT pour l’accès sécurisé.

---

## 9. Ressources complémentaires

- [[Backend]]
- [[Guide rapide frontend]](https://github.com/Project-In3-Uds/amcloud-reservation/wiki/Guide-rapide--Frontend)
- [[Guide global plateforme]](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)

---

_N’hésitez pas à adapter ce guide en fonction de vos environnements (dev, test, prod) ou de vos outils spécifiques._