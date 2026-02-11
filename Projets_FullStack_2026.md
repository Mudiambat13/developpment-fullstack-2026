# Projets Full Stack pour Apprendre - 2026

## Pourquoi faire des projets?

En 2026, le marché du travail est très compétitif. Les entreprises cherchent:
- ✅ **Des portfolios avec du code réel** - Les projets prouvent vos compétences
- ✅ **Une expérience pratique** - La théorie sans code = 0 valeur
- ✅ **Des problèmes résolus** - Les projets montrent vos capacités à déboguer
- ✅ **Du code maintenable** - Architecture et bonnes pratiques appliquées
- ✅ **De la créativité** - Votre propre vision + exécution technique

**Sans projets = Très difficile de trouver un job en 2026!**

---

## Les 7 Projets Essentiels

### 📋 Projet 1: Portfolio Personnel Statique

**Niveau:** Débutant (Semaines 1-3)

**Pourquoi le faire:**
- Apprendre HTML & CSS proprement
- Créer votre présence en ligne
- Premier projet à montrer aux recruteurs
- Pratique du Responsive Design

**Technologies:**
- HTML5 sémantique
- CSS (Flexbox & Grid)
- Mobile-first design

**Ce qu'on apprend:**
- Structure HTML correcte
- CSS moderne
- Design responsive
- Accessibilité basique

**À inclure:**
```
- Header avec navigation
- Section About/Bio
- Galerie de projets (vide pour l'instant)
- Section de contact (liens)
- Footer
- Mobile responsive
```

**Ressources:**
- [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid)
- [Flexbox Froggy](https://flexboxfroggy.com) - Jeu pour apprendre Flexbox

**Durée:** 2-3 semaines
**Difficulté:** ⭐

---

### 🎯 Projet 2: Todo App Vanilla JavaScript

**Niveau:** Débutant+ (Semaines 4-6)

**Pourquoi le faire:**
- Apprendre DOM manipulation vraiment
- Comprendre JavaScript sans framework
- Local Storage (données persistantes)
- Introduction aux événements et closures

**Technologies:**
- HTML & CSS
- Vanilla JavaScript (pas de framework!)
- Local Storage API
- Fetch API (optionnel)

**Ce qu'on apprend:**
- DOM manipulation
- Event listeners
- ES6+ features (arrow functions, destructuring)
- Array methods (map, filter, find)
- Closures et scope
- Debugging avec console

**Fonctionnalités:**
```
✓ Ajouter une todo
✓ Marquer comme complétée
✓ Supprimer une todo
✓ Persister les données (localStorage)
✓ Filtrer (Toutes, Actives, Complétées)
✓ Compteur de tâches
✓ Design attractive
```

**Ressources:**
- [MDN DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [JavaScript.info Events](https://javascript.info/events)
- [FreeCodeCamp Vanilla JS](https://www.freecodecamp.org)

**Durée:** 2-3 semaines
**Difficulté:** ⭐⭐

**Pourquoi pas un framework?**
En 2026, les recruteurs veulent voir que vous comprenez JavaScript. Un dev qui ne sait faire que du React sans JS solide = pas embauché.

---

### ⚛️ Projet 3: Blog avec React

**Niveau:** Intermédiaire (Semaines 7-10)

**Pourquoi le faire:**
- Apprendre React proprement avec Hooks
- Composants réutilisables
- Routing avec React Router
- Gestion de state simple

**Technologies:**
- React (Hooks: useState, useEffect, useContext)
- React Router v6+
- CSS Modules ou Tailwind
- Vite ou Create React App
- JSON ou API mockée

**Ce qu'on apprend:**
- Composants fonctionnels
- Hooks (useState, useEffect, useCallback)
- Props et composition
- React Router
- Conditional rendering
- Lifting state up
- useContext pour le state global simple

**Fonctionnalités:**
```
✓ Page d'accueil avec liste d'articles
✓ Page de détail pour chaque article
✓ Navigation entre pages (Router)
✓ Catégories d'articles
✓ Recherche d'articles
✓ Page About
✓ Design moderne avec Tailwind
✓ Dark mode (optionnel)
```

**Données:**
```json
// data.json (ou backend plus tard)
[
  {
    "id": 1,
    "title": "Mon premier article",
    "category": "Tech",
    "content": "...",
    "date": "2026-02-11",
    "author": "Vous"
  }
]
```

**Ressources:**
- [React Official Docs](https://react.dev)
- [React Router](https://reactrouter.com)
- [FreeCodeCamp React Course](https://www.freecodecamp.org)
- [Scrimba React](https://scrimba.com)

**Durée:** 4 semaines
**Difficulté:** ⭐⭐⭐

**Étapes:**
1. Setup avec Vite
2. Créer composants basiques
3. Ajouter Router
4. Intégrer Tailwind
5. Ajouter fonctionnalités progressivement

---

### 🔐 Projet 4: API REST avec Node.js & Express

**Niveau:** Intermédiaire (Semaines 11-13)

**Pourquoi le faire:**
- Comprendre le backend vraiment
- APIs REST (très demandé en 2026)
- Middleware et architecture
- Préparation pour les vrais projets

**Technologies:**
- Node.js & Express
- PostgreSQL ou MongoDB
- Prisma ou Mongoose
- JWT pour l'auth
- Postman pour tester
- ESLint + Prettier

**Ce qu'on apprend:**
- Serveur HTTP et routing
- RESTful API design
- CRUD operations
- Middleware (auth, validation, error handling)
- Validation de données
- Logging
- Testing avec Jest/Supertest
- Security basics (CORS, helmet)

**Endpoints à créer:**
```
POST   /api/auth/register      - Créer un compte
POST   /api/auth/login         - Se connecter
GET    /api/posts              - Lister tous les articles
POST   /api/posts              - Créer un article
GET    /api/posts/:id          - Détail d'un article
PUT    /api/posts/:id          - Modifier un article
DELETE /api/posts/:id          - Supprimer un article
GET    /api/comments/:postId   - Commentaires d'un article
POST   /api/comments           - Ajouter un commentaire
```

**Structure du projet:**
```
src/
  ├── routes/
  │   ├── auth.js
  │   ├── posts.js
  │   └── comments.js
  ├── controllers/
  │   ├── authController.js
  │   ├── postsController.js
  │   └── commentsController.js
  ├── middleware/
  │   ├── auth.js
  │   ├── validation.js
  │   └── errorHandler.js
  ├── models/
  │   ├── user.js
  │   ├── post.js
  │   └── comment.js
  ├── config/
  │   └── database.js
  └── app.js
```

**Ressources:**
- [Express Documentation](https://expressjs.com)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [REST API Design Guide](https://restfulapi.net)
- [Prisma Docs](https://www.prisma.io/docs)
- [JWT Guide](https://jwt.io/introduction)

**Durée:** 3-4 semaines
**Difficulté:** ⭐⭐⭐⭐

**Pourquoi c'est crucial:**
- 90% des jobs web demandent une API backend
- Comprendre REST = comprendre le web
- Fondation pour les microservices

---

### 🔗 Projet 5: App Full Stack Intégrée

**Niveau:** Avancé (Semaines 14-18)

**Pourquoi le faire:**
- Connecter frontend ET backend
- Architecture complète
- Authentication côté client-serveur
- Erreurs CORS et authentification
- Proche d'un vrai projet

**Technologies:**
- **Frontend:** React + Vite + Tailwind
- **Backend:** Node.js + Express + PostgreSQL
- **Auth:** JWT + Refresh tokens
- **Validations:** Frontend + Backend
- **Deployment:** Vercel + Railway

**Ce qu'on apprend:**
- Architecture full stack
- CORS et requêtes cross-origin
- Stockage de tokens sécurisé
- Refresh tokens
- Requests interceptors
- Error handling complet
- Loading states et spinners
- Validation côté client/serveur

**Idée:** App Note-Taking avec Authentification

```
Fonctionnalités:
✓ Inscription/Connexion/Logout
✓ Créer une note
✓ Lister ses notes
✓ Éditer une note
✓ Supprimer une note
✓ Partager une note (lien public)
✓ Voir les notes partagées
✓ Catégories/Tags
✓ Recherche
✓ Design moderne et responsive
✓ Mode dark/light
```

**Architecture:**

Frontend:
```
- Services (API calls)
- Auth context
- Custom hooks
- Pages (Login, Signup, Dashboard, Note)
- Components (NoteCard, Editor, etc)
```

Backend:
```
- Auth routes avec JWT
- Notes CRUD
- Sharing system
- Validations complètes
- Error handling
```

**Durée:** 4-5 semaines
**Difficulté:** ⭐⭐⭐⭐

**Défis à surmonter:**
- CORS et headers
- Token expiration et refresh
- State synchronization
- Optimistic updates
- Error boundaries

**Ressources:**
- [Token-based Auth](https://auth0.com/learn/token-based-authentication-javascript)
- [Securing REST APIs](https://www.youtube.com/watch?v=_wJxcjyMTiE)
- [React Custom Hooks](https://react.dev/reference/react#hooks)

---

### 🐳 Projet 6: Dockeriser & Déployer

**Niveau:** Avancé (Semaines 19-20)

**Pourquoi le faire:**
- DevOps est crucial en 2026
- Déployer en production = vraie valeur
- Portfolio avec déploiement = big plus
- Pratique Docker et CI/CD

**Technologies:**
- Docker & Docker Compose
- GitHub Actions
- Vercel ou Railway
- Monitoring basique

**Ce qu'on apprend:**
- Créer Dockerfiles
- Docker Compose pour dev environment
- CI/CD pipelines
- Déploiement automatique
- Logs et monitoring
- Variables d'environnement

**Étapes:**

1. **Backend Dockerfile**
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

2. **Docker Compose** (local dev)
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: postgresql://user:password@postgres:5432/myapp
    depends_on:
      - postgres

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
```

3. **GitHub Actions** (CI/CD)
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Test
        run: npm test
      
      - name: Deploy to Railway
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
        run: railway deploy
```

4. **Déployer avec Railway ou Render**
- Connecter GitHub repo
- Auto-deploy on push
- Environment variables
- Monitor les logs

**Durée:** 2-3 semaines
**Difficulté:** ⭐⭐⭐⭐

**Pourquoi c'est important en 2026:**
- Les devs qui peuvent déployer = plus embauchables
- Cloud skills = compétence clé
- DevOps est partout maintenant

---

### 🚀 Projet 7: Contribution à l'Open Source

**Niveau:** Avancé (Continu)

**Pourquoi le faire:**
- Apprendre du code réel d'autres devs
- Build votre réputation
- Nombreuses entreprises voient GitHub
- Portfolio authentique
- Réseau tech

**Comment commencer:**

1. **Choisir un projet** (beginner-friendly)
   - Chercher "good first issue"
   - Sur GitHub, CodeTriage
   - Projectes populaires avec bonne doc

2. **Contributions simples:**
   - Corriger des typos
   - Améliorer la documentation
   - Ajouter des tests
   - Corriger des bugs

3. **Projets recommandés:**
   - [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)
   - [First Timers Only](https://www.firsttimersonly.com)
   - [Up For Grabs](https://up-for-grabs.net)
   - Des libs que vous utilisez

**Durée:** Continu (1-2 heures/semaine)
**Difficulté:** ⭐⭐⭐

**Bénéfices:**
```
✓ Code review feedback de vrais devs
✓ Git workflow réel (PRs, branches)
✓ Collaboration
✓ Listed on GitHub profile
✓ Fait vraiment bien sur un CV
```

**Ressources:**
- [How to contribute](https://opensource.guide/how-to-contribute)
- [GitHub Skills - Open Source](https://skills.github.com)

---

## 📊 Résumé des Projets

| Projet | Niveau | Durée | Focus | Pourquoi? |
|--------|--------|-------|-------|----------|
| 1. Portfolio | Débutant | 2-3 sem | HTML/CSS | Vitrine + fondamentaux |
| 2. Todo App | Débutant+ | 2-3 sem | Vanilla JS | Comprendre JS réellement |
| 3. Blog React | Intermédiaire | 4 sem | React/Router | Framework moderne |
| 4. API Rest | Intermédiaire | 3-4 sem | Backend/DB | Cœur du web |
| 5. Full Stack | Avancé | 4-5 sem | Integration | App complète |
| 6. DevOps | Avancé | 2-3 sem | Deploy/Docker | Compétence 2026 |
| 7. Open Source | Avancé | Continu | Collaboration | Portfolio authentique |

**Durée totale:** ~20-25 semaines (5-6 mois) avec projets complets

---

## 🎯 Pourquoi Faire Ces Projets Spécifiquement en 2026?

### 1. **Le marché demande du code, pas de certificats**
En 2026, les bootcamps et formations en ligne sont partout. Les entreprises mettent donc plus d'accent sur:
- Code réel sur GitHub
- Portfolio démonstrable
- Compétences pratiques (pas juste théorie)

### 2. **Full Stack est le standard minimum**
En 2026, même les "frontend devs" doivent:
- Comprendre les APIs
- Savoir faire un backend simple
- Deployer leur code
- Git et DevOps basics

### 3. **React reste dominant**
Bien que Svelte/Vue grandissent, React reste l'incontournable:
- Plus d'offres d'emploi
- Meilleures ressources
- Plus grande communauté
- Compétences transférables

### 4. **Node.js pour le backend**
JavaScript partout = compétence très demandée:
- Un seul langage front/back
- Grosse communauté
- Nombreuses jobs
- Moins de friction tech stack

### 5. **DevOps n'est plus optionnel**
En 2026, Docker & déploiement cloud:
- Attendus même pour junior devs
- Augmente signifiquement les salaires
- Compétence critique manquante
- Facile à apprendre comparé à avant

### 6. **GitHub est votre CV en 2026**
Les recruteurs regardent:
- Votre GitHub public
- Commits et contributions
- Code quality et documentation
- Activity et collaboration

**Sans projets visibles = invisible aux entreprises**

### 7. **Éviter les "tutorial hell"**
En 2026, tout le monde a suivi les tutos:
- Les hiring managers savent l'identifier
- Ils veulent voir VOS projets personnels
- YOUR solutions to real problems
- Capacité à créer sans guide

---

## 💡 Conseils pour les Projets

### ✅ Faites-les COMPLETS
Ne laissez pas des projets à 50%! Un projet complet = bien mieux qu'5 projets à moitié

### ✅ Deployez-les
L'avoir en ligne compte BEAUCOUP:
- Blog en live sur Vercel/Netlify
- API accessible publiquement
- Lien clickable dans le portfolio

### ✅ Documentez-les
README bien fait = professionnel:
```markdown
# My Awesome App

## Features
- Authentification
- CRUD complet
- ...

## Tech Stack
- React, Node.js, PostgreSQL

## How to Run
```npm install && npm start```

## Live Demo
https://link-to-deployed-app.com

## GitHub
[Link to repo]
```

### ✅ Améliorez progressivement
Après finalisation:
- Refactor du code
- Tests écrits
- Performance optimisée
- Sécurité améliorée
- Documentation enrichie

### ✅ Partagez votre progression
En 2026, la visibilité aide:
- Posts sur LinkedIn
- Articles sur vos projets
- Twitter/X updates
- GitHub discussions
- Communautés Discord

---

## 🔥 Ordre Recommandé

```
Semaines 1-3:   Portfolio HTML/CSS
Semaines 4-6:   Todo vanilla JS
Semaines 7-10:  Blog avec React
Semaines 11-13: API REST backend
Semaines 14-18: App Full Stack intégrée
Semaines 19-20: Docker & Deploy
En parallèle:   Open Source contributions
```

Après cette progression = **Vous êtes prêt pour un junior dev job en 2026!**

---

## Ressources par Projet

### Blogs & Tutoriels
- [freeCodeCamp](https://www.freecodecamp.org) - Tous les projets
- [Dev.to](https://dev.to) - Articles de devs réels
- [Hashnode](https://hashnode.com) - Tech blogs
- [Medium](https://medium.com) - Articles variés

### Inspiration & Idées
- [Awesome Lists](https://github.com/awesome-lists/awesome)
- [Project Ideas](https://github.com/florinpop17/app-ideas)
- [Real World](https://github.com/gothinkster/realworld)

### Community
- [Dev.to Community](https://dev.to) - Frontend/Backend discussions
- [r/learnprogramming](https://reddit.com/r/learnprogramming)
- [Discord Communities](https://disboard.org) - Tech communities

---

## Conclusion

**En 2026, vous n'êtes pas employable sans projets.**

Les 7 projets proposés couvrent:
- ✅ Fondamentaux HTML/CSS/JS
- ✅ Framework moderne (React)
- ✅ Backend solide
- ✅ Architecture full stack
- ✅ DevOps & Deployment
- ✅ Collaboration open source

**Faire ces projets = You're ready to code professionally.**

N'attendez pas la perfection. **Commencez dès aujourd'hui!**

---

*Guide créé en février 2026*
*Projets évoluent avec la tech mais les principes restent*
