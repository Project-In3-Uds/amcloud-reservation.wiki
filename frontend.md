# Documentation Frontend — amcloud-reservation

Ce dossier contient l’application frontend du service **amcloud-reservation**.  
Elle permet à l’utilisateur d’interagir avec l’API de réservation via une interface web moderne (ex : React, Angular, Vue…).

---

## 1. Prérequis

- [Node.js](https://nodejs.org/) (version recommandée : >=18.x)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)
- Navigateur web moderne

---

## 2. Installation

```bash
cd frontend
npm install
# ou
yarn install
```

---

## 3. Lancement en mode développement

```bash
npm start
# ou
yarn start
```
L’application sera généralement accessible sur [http://localhost:3000](http://localhost:3000).

---

## 4. Structure typique

```
frontend/
├── package.json
├── README.md
├── public/
│   └── index.html
└── src/
    ├── App.js
    ├── index.js
    ├── components/
    │   └── ReservationForm.js
    ├── services/
    │   └── reservationApi.js
    ├── styles/
    │   └── app.css
    └── ... (autres composants, pages, hooks, etc.)
```

- **public/** : Fichiers statiques (HTML, images, favicon…)
- **src/** : Code source de l’application
  - **components/** : Composants réutilisables (formulaires, listes de réservations…)
  - **services/** : Fonctions pour l’appel à l’API backend
  - **styles/** : Feuilles de style CSS ou équivalent

---

## 5. Configuration

- Les variables d’environnement frontend peuvent être placées dans un fichier `.env` à la racine du dossier `frontend/` (ex : `REACT_APP_API_URL`).
- Exemple pour React :
  ```
  REACT_APP_API_URL=http://localhost:8084/api/reservations
  ```
- Pensez à adapter cette URL selon l’environnement (développement, production…).

---

## 6. Construction pour la production

```bash
npm run build
# ou
yarn build
```
Le build final sera généré dans le dossier `build/`, prêt à être servi par un serveur web ou intégré à une image Docker.

---

## 7. Linter et formatage (optionnel)

- Ajoutez ESLint et Prettier pour garantir la qualité et la cohérence du code :
  ```bash
  npm install --save-dev eslint prettier
  ```

---

## 8. Bonnes pratiques

- Organisez les composants par fonctionnalité.
- Commentez le code pour faciliter la prise en main par d’autres développeurs.
- Pensez à gérer les erreurs lors des appels à l’API (affichage de messages clairs).
- Versionnez le fichier `README.md` pour documenter toute évolution du frontend.

---

## 9. Ressources complémentaires

- [Documentation React](https://react.dev/)
- [Axios (client HTTP)](https://axios-http.com/)
- [React Router](https://reactrouter.com/)

---

## 10. Pour aller plus loin

- [[README principal du projet]](../README.md)
- [[Documentation Backend]](../backend/README.md)

---

_N’hésitez pas à adapter ce guide si vous utilisez un autre framework (Angular, Vue…) ou selon les spécificités de votre application._