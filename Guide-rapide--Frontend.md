# Guide de Démarrage Rapide — Frontend amcloud-reservation

Ce guide vous explique comment installer, lancer et tester rapidement l’interface web du service **amcloud-reservation**.

---

## 1. Prérequis

- [Node.js](https://nodejs.org/) (recommandé : >=18.x)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)

---

## 2. Installation des dépendances

```bash
cd frontend
npm install
# ou
yarn install
```

---

## 3. Configuration (optionnelle)

- Pour cibler une API différente, créez un fichier `.env` à la racine de `frontend/` :
  ```
  REACT_APP_API_URL=http://localhost:8084/api/reservations
  ```
- Adaptez cette URL selon votre environnement (local, test, production…).

---

## 4. Lancement en mode développement

```bash
npm start
# ou
yarn start
```
- L’application est accessible sur [http://localhost:3000](http://localhost:3000) par défaut.

---

## 5. Construction pour la production

```bash
npm run build
# ou
yarn build
```
- Le build final se trouve dans le dossier `build/` (prêt pour déploiement serveur/Docker).

---

## 6. Autres commandes utiles

- **Linter (qualité de code)** :
  ```bash
  npm run lint
  # ou
  yarn lint
  ```
- **Tests unitaires (si définis)** :
  ```bash
  npm test
  # ou
  yarn test
  ```

---

## 7. Ressources complémentaires

- [[frontend]]
- [Guide de démarrage backend](../backend/README.md)
- [Guide global plateforme](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)
---

_N’hésitez pas à enrichir ce guide avec d’autres commandes ou astuces spécifiques à votre stack frontend._