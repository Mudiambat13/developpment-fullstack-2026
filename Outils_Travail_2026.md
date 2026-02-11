# Outils de Travail Essentiels pour Développeur - 2026

## 📌 Tl;dr - Setup Minimum en 2026

```bash
# Éditeur
VS Code

# Version Control
Git + GitHub

# Runtime/Package Manager
Node.js + npm

# Database
PostgreSQL

# API Testing
Postman ou Insomnia

# DevOps
Docker Desktop

# Deployment
Vercel (Frontend) + Railway/Render (Backend)

# Communication
Discord + Slack

# Gratuit? OUI, tout!
```

---

## 🎯 Pourquoi les bons outils en 2026?

- ✅ **Productivité** - Bons outils = 10x plus rapide
- ✅ **Code quality** - Linting, formatting automatiques
- ✅ **Debugging** - Trouver les bugs rapidement
- ✅ **Collaboration** - Travailler en équipe sans chaos
- ✅ **Deployment** - Automatiser le déploiement
- ✅ **Monitoring** - Savoir ce qui se passe en prod
- ✅ **Learning** - Les tools modernes facilitent l'apprentissage

---

## 1️⃣ Éditeur de Code

### VS Code (Recommandé - Gratuit)

**Pourquoi c'est le standard en 2026:**
- Gratuit et open source
- Extensible avec 100k+ extensions
- Très léger mais puissant
- Excellent debugging intégré
- Git integration native
- Terminal intégré
- Marché de facto: 80%+ des devs l'utilisent

**Installation:**
- [Download VS Code](https://code.visualstudio.com)
- Prend 5 minutes

**Extensions essentielles (gratuites):**

```
Nom                         Utilité
─────────────────────────────────────────────────────
Prettier                    Format code automatique
ESLint                      Lint JavaScript/TypeScript
Live Server                 Preview HTML en local
REST Client                 Test API dans VS Code
Thunder Client              Alternative Postman
Peacock                     Couleurs workspaces
GitLens                     Git integration avancée
Error Lens                  Show errors inline
Thunder Client              API client intégré
Docker                      Docker extension
Markdown Preview Enhanced   Preview markdown
Copilot                     AI assistance (payant)
```

**Configuration de base (settings.json):**

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "editor.fontSize": 14,
  "editor.fontFamily": "'Fira Code', monospace",
  "editor.tabSize": 2,
  "files.autoSave": "onFocusChange",
  "git.autofetch": true
}
```

### Alternatives 2026:

**Jetbrains IDEs** (Payant mais excellent)
- IntelliJ IDEA (Java, Kotlin, Go)
- WebStorm (JavaScript/TypeScript)
- PyCharm (Python)
- Rider (C#)
- Ressource: [JetBrains](https://www.jetbrains.com)

**Vim/Neovim** (Gratuit, courbe d'apprentissage)
- Pour powerusers
- Terminal-based
- Pas nécessaire pour débuter

**Sublime Text** (Payant mais excellent)
- Très léger
- Rapide
- Moins extension que VS Code

**Conseil en 2026:**
**VS Code = meilleur choix. Gratuit, puissant, extensible. Pas de raison de ne pas l'utiliser.**

---

## 2️⃣ Terminal et Shell

### Windows en 2026

**Terminal moderne: Windows Terminal** (Gratuit)
- Téléchargement: Microsoft Store
- Support PowerShell, CMD, WSL
- Moderne et customizable
- Intégré dans VS Code

**Shell à utiliser:**
- **PowerShell 7+** - Modern, cross-platform
- **WSL2** (Windows Subsystem for Linux) - Linux on Windows!
- **Bash** (via WSL2 ou Git Bash)

**Installation WSL2 (Recommandé):**
```powershell
# Ouvrir PowerShell admin
wsl --install
# Installe Ubuntu par défaut

# Après installation, en WSL:
sudo apt update && sudo apt upgrade
```

**Pourquoi WSL2 en 2026:**
- Linux tools sur Windows
- Docker natif + rapide
- Node.js/Python/Go natif
- Bash shell + scripts
- Beaucoup plus facile que avant

### Linux/Mac

**Terminal natif:**
- macOS: Terminal ou iTerm2
- Linux: Bash ou Zsh natif

**Shell moderne (tous OS):**
- **Zsh** - Plus puissant que Bash
- **Fish** - User-friendly
- **Bash 5+** - Amélioré

**Customisation avec Oh-My-Zsh:**
```bash
# Installation
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Plugins recommandés dans ~/.zshrc
plugins=(git node npm docker vscode)
```

### Outils Terminal essentiels

**Git Bash** (Windows sans WSL)
- Télécharge: [git-scm.com](https://git-scm.com)
- Bash shell natif sur Windows

**Tmux** (Terminal multiplexer)
- Multiple windows/panes in terminal
- Session persistent
- Ressource: [Tmux Guide](https://github.com/tmux/tmux/wiki)

**Alias utiles à créer:**

```bash
# Dans ~/.bashrc ou ~/.zshrc
alias ll='ls -la'
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m'
alias gp='git push'
alias gpu='git pull'
alias dev='npm run dev'
alias test='npm run test'
alias lint='npm run lint'
alias format='npm run format'
```

**Conseil en 2026:**
**Windows users: installez WSL2 immédiatement. Change votre vie de dev.**

---

## 3️⃣ Version Control & Git

### Git (Gratuit, indispensable)

**Installation:**
- [git-scm.com](https://git-scm.com)
- Configuration de base:

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
git config --global core.editor "code"  # VS Code comme éditeur
```

### GitHub (Gratuit)

**Pourquoi GitHub en 2026:**
- Plateforme standard (Microsoft ownership)
- 100M+ developers
- Gratuit pour public/private repos
- GitHub Actions (CI/CD gratuit!)
- Tons of integrations
- Your portfolio is public

**Créer un compte:**
- [github.com/signup](https://github.com/signup)
- Free plan = illimité repos + GitHub Pages

**Ressources GitHub:**
- [GitHub Skills](https://skills.github.com) - Apprentissage interactif gratuit!
- [GitHub Docs](https://docs.github.com)

### Alternatives (moins populaires)

**GitLab**
- Open source version control
- Gratuit et auto-hostable
- Ressource: [gitlab.com](https://gitlab.com)

**Gitea**
- Self-hosted, ultra-léger
- Perfect pour serveur personnel
- Ressource: [gitea.io](https://gitea.io)

### Workflows Git à apprendre

**Daily workflow:**
```bash
# Cloner un repo
git clone <url>

# Créer une branche
git checkout -b feature/mon-feature

# Faire des changes
# ... edit files ...

# Ajouter et commit
git add .
git commit -m "Décrire le changement"

# Push vers GitHub
git push origin feature/mon-feature

# Créer PR sur GitHub (merge avec main)
```

**Conseil en 2026:**
**Git + GitHub = compétence absolue. Tous les jobs l'utilisent. Débutez en jour 1 d'apprentissage.**

---

## 4️⃣ Runtime & Package Managers

### Node.js & npm (Gratuit)

**Installation:**
- [nodejs.org](https://nodejs.org) - LTS version recommandée
- npm inclus (Node Package Manager)

**Vérifier installation:**
```bash
node --version  # v18.x ou v20.x en 2026
npm --version   # 9.x ou 10.x
```

**Package.json essentiels:**

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "Mon super app",
  "main": "index.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "jest",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0",
    "jest": "^29.0.0"
  }
}
```

### Alternatives Node:

**pnpm** (Plus moderne)
```bash
npm install -g pnpm
# Plus rapide, meilleure gestion des dépendances
```

**Yarn** (Moins populaire maintenant)
```bash
npm install -g yarn
# Alternatif à npm
```

**Conseil en 2026:**
**npm natif est suffisant pour débuter. Passez à pnpm si vous voulez plus de contrôle.**

### Python & pip

**Installation:**
- [python.org](https://python.org)
- pip inclus (Python Package Manager)

**Virtual environment (recommandé!):**
```bash
# Créer
python -m venv venv

# Activer (Windows)
venv\Scripts\activate

# Activer (Linux/Mac)
source venv/bin/activate

# Installer packages
pip install flask pandas numpy
```

**requirements.txt:**
```
flask==2.3.0
sqlalchemy==2.0.0
python-dotenv==1.0.0
```

**Conseil en 2026:**
**Toujours utiliser virtual environments pour projets Python. Évite des conflits de versions.**

---

## 5️⃣ Build Tools & Bundlers

### Vite (Recommandé - Gratuit)

**Pourquoi Vite en 2026:**
- Super rapide (rollup-based)
- HMR (Hot Module Replacement) instantané
- Support TypeScript natif
- Minimal configuration
- Standard moderne

**Installation:**
```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

**Config vite.config.js:**
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true  // Ouvre auto le navigateur
  }
})
```

### Webpack (Classique mais lourd)

**Pour les gros projets complexes:**
- [webpack.js.org](https://webpack.js.org)
- Config peut être compliquée
- Moins recommandé que Vite maintenant

### esbuild (Ultra rapide)

**Pour projets simples:**
- Bundler très rapide en Go
- Minimal configuration
- Ressource: [esbuild.github.io](https://esbuild.github.io)

**Conseil en 2026:**
**Vite = nouveau standard. C'est ce qu'il faut utiliser pour React/Vue nouveaux projets.**

---

## 6️⃣ Linting & Formatting

### ESLint (Recommandé)

**Installation:**
```bash
npm install --save-dev eslint
npx eslint --init  # Setup interactif

# Ou config de base
npm install --save-dev eslint eslint-config-prettier
```

**.eslintrc.json:**
```json
{
  "env": {
    "browser": true,
    "node": true,
    "es2021": true
  },
  "extends": [
    "eslint:recommended",
    "prettier"
  ],
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "error"
  }
}
```

**Commandes:**
```bash
npx eslint .              # Check all files
npx eslint --fix .        # Fix auto
```

### Prettier (Formatting)

**Installation:**
```bash
npm install --save-dev prettier
```

**.prettierrc:**
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "printWidth": 80
}
```

**Commandes:**
```bash
npx prettier --write .   # Format all files
```

**VS Code Integration:**
- Install Prettier extension
- Set as default formatter
- Format on save automatically

### Stylelint (CSS Linting)

**Installation:**
```bash
npm install --save-dev stylelint stylelint-config-standard
```

**Conseil en 2026:**
**Prettier + ESLint = standard. C'est gratuit et sauve du temps. Setup en 5 minutes.**

---

## 7️⃣ API Testing & HTTP Clients

### Postman (Gratuit version)

**Installation:**
- [postman.com/downloads](https://www.postman.com/downloads)
- Gratuit cloud-based (avec limite)
- Desktop app

**Utilité:**
- Test des API endpoints
- Authentification (Bearer tokens, etc)
- Environments variables
- Collections et scripts
- Documentation auto

**Alternatives gratuites:**

**Insomnia** (Gratuit)
- Lightweight alternative
- Meilleure UX que Postman
- Ressource: [insomnia.rest](https://insomnia.rest)

**Thunder Client** (VS Code Extension)
- Gratuit
- Directement dans VS Code!
- Excellent pour dev rapide
- Marché: recherchez "Thunder Client"

**REST Client** (VS Code Extension)
- Super léger
- Define requests in .http files
- Marché: "REST Client"

### Exemple REST Client (.http file):

```http
### GET tous les users
GET http://localhost:3000/api/users

### GET user spécifique
GET http://localhost:3000/api/users/1

### POST créer user
POST http://localhost:3000/api/users
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}

### PUT modifier user
PUT http://localhost:3000/api/users/1
Content-Type: application/json

{
  "name": "Jane"
}

### DELETE user
DELETE http://localhost:3000/api/users/1
```

**Conseil en 2026:**
**Thunder Client > Postman pour développement. Plus léger et intégré. Postman pour équipe.**

---

## 8️⃣ Database Tools

### DBeaver (Gratuit!)

**Pourquoi DBeaver:**
- GUI universal pour ALL databases
- Gratuit (Community Edition)
- Support PostgreSQL, MySQL, MongoDB, etc
- Query editor excellent
- Data visualization

**Installation:**
- [dbeaver.io](https://dbeaver.io)
- Community Edition gratuit

**Features:**
- Connect to any database
- Query editor with autocompletion
- ERD diagram generation
- Data export/import
- Pretty print queries

### pgAdmin (PostgreSQL)

**Gratuit et web-based:**
```bash
# Docker way (easiest)
docker run -p 80:80 dpage/pgadmin4

# Puis accédez à http://localhost
```

**Ou installation locale:**
- [pgadmin.org](https://www.pgadmin.org)

### MongoDB Compass

**Gratuit MongoDB client:**
- [mongodb.com/products/compass](https://www.mongodb.com/products/compass)
- GUI pour MongoDB
- Query builder visuel

### CLI Tools

**PostgreSQL CLI:**
```bash
psql -U username -d database_name
```

**MongoDB CLI:**
```bash
mongosh  # MongoDB Shell moderne
```

**MySQL CLI:**
```bash
mysql -u username -p database_name
```

**Conseil en 2026:**
**DBeaver = excellent choice. Polyvalent, gratuit, puissant. Utilisez-le pour tous les DB.**

---

## 9️⃣ DevOps & Containerization

### Docker (Gratuit)

**Pourquoi Docker en 2026:**
- Standard industry pour applications
- Isolate dependencies
- "Works on my machine" → Works anywhere
- Microservices essential
- Kubernetes requirement

**Installation:**
- [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
- Gratuit avec Docker Desktop Community
- Inclut Docker Compose

**Dockerfile de base:**

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Docker Compose (pour dev):**

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://user:password@postgres:5432/myapp
    depends_on:
      - postgres

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Commandes Docker essentielles:**

```bash
# Build image
docker build -t my-app .

# Run container
docker run -p 3000:3000 my-app

# Docker Compose (dev)
docker-compose up
docker-compose down

# View logs
docker logs <container_id>

# Access container shell
docker exec -it <container_id> /bin/sh
```

### Alternatives Containerization:

**Podman** (Container engine, Docker alternative)
- Moins populaire que Docker
- Plus léger
- Ressource: [podman.io](https://podman.io)

**Conseil en 2026:**
**Docker = standard. Apprenez-le dès maintenant. C'est partout en 2026.**

---

## 🔟 CI/CD & Automation

### GitHub Actions (Gratuit!)

**Pourquoi GitHub Actions:**
- Intégré à GitHub
- Gratuit pour public repos
- 2000 minutes/mois gratuit
- Trigger sur push, PR, schedule
- Run tests, build, deploy auto

**Exemple workflow (.github/workflows/test.yml):**

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - name: Install dependencies
        run: npm install
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm run test
```

**Deployment Example:**

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

### GitLab CI (Self-hosted)

**Alternative open-source:**
- [about.gitlab.com/stages-devops-lifecycle/continuous-integration](https://about.gitlab.com/stages-devops-lifecycle/continuous-integration)
- Plus puissant que GitHub Actions
- Gratuit self-hosted

### Ressources:
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)

**Conseil en 2026:**
**GitHub Actions = parfait pour débuter. Gratuit, intégré, facile. Setup en 10 minutes.**

---

## 1️⃣1️⃣ Deployment Platforms

### Frontend: Vercel (Gratuit!)

**Pourquoi Vercel:**
- Créé par le team Next.js
- Gratuit pour personal projects
- Deploy auto on push
- Preview URLs pour PR
- Built-in CI/CD
- Edge functions

**Deployment:**
```bash
# Via CLI
npm i -g vercel
vercel

# Ou connecter GitHub repo directement sur vercel.com
```

### Frontend Alternative: Netlify

**Aussi excellent:**
- [netlify.com](https://netlify.com)
- Gratuit avec limitations
- Netlify functions (serverless)
- Form handling
- Resource: [netlify.com/pricing](https://www.netlify.com/pricing)

### Backend: Railway ou Render (Gratuit!)

**Railway:**
- [railway.app](https://railway.app)
- $5 free credits monthly
- PostgreSQL, Redis, Node.js all included
- Very generous free tier

**Render:**
- [render.com](https://render.com)
- Free tier avec limitations
- Auto-redeploy on push
- PostgreSQL free

**Heroku Alternative (payant):**
- Autrefois gratuit
- Maintenant $7+/month pour hobby apps
- Mais excellent pour production

### Deploy Script Example:

```bash
# Railway
railway up

# Render
git push render main

# Docker Hub + Railway
docker build -t my-app .
docker tag my-app:latest myuser/my-app:latest
docker push myuser/my-app:latest
# Puis configure Railway pour pull from Docker Hub
```

**Conseil en 2026:**
**Vercel (frontend) + Railway (backend) = gratuit et excellent. Perfect pour débuter.**

---

## 1️⃣2️⃣ Testing Tools

### Jest (Gratuit)

**Pourquoi Jest:**
- Framework testing pour JavaScript
- Snapshots testing
- Coverage reporting
- Mock built-in
- Très populaire

**Installation:**
```bash
npm install --save-dev jest
```

**jest.config.js:**
```javascript
module.exports = {
  testEnvironment: 'node',
  collectCoverage: true,
  coverageDirectory: 'coverage',
  testMatch: ['**/__tests__/**/*.js', '**/?(*.)+(spec|test).js']
}
```

**Example test:**

```javascript
// math.test.js
const add = (a, b) => a + b;

describe('Math operations', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });
});
```

**Run tests:**
```bash
npm test
npm test -- --coverage
```

### React Testing Library

```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom
```

**Example:**
```javascript
import { render, screen } from '@testing-library/react';
import Button from './Button';

test('renders button with text', () => {
  render(<Button>Click me</Button>);
  expect(screen.getByText('Click me')).toBeInTheDocument();
});
```

### Pytest (Python)

```bash
pip install pytest
pytest  # Run all tests
```

**Conseil en 2026:**
**Tests = indispensable. Apprenez Jest/Testing Library. Les entreprises exigent.**

---

## 1️⃣3️⃣ Monitoring & Debugging

### Chrome DevTools (Gratuit, intégré!)

**Browser DevTools essentiels:**
- Elements/Inspector - HTML/CSS
- Console - JavaScript debugging
- Network - HTTP requests
- Performance - Speed analysis
- Storage - Cookies, localStorage, etc

**Keybinds:**
```
F12 ou Ctrl+Shift+I  - Ouvrir DevTools
Ctrl+Shift+C         - Element picker
Ctrl+Shift+J         - Console
Ctrl+Shift+E         - Network tab
```

### VS Code Debugger

**Built-in debugging:**
- F5 pour lancer
- Breakpoints en clicking ligne number
- Variables watch
- Step through code

**.vscode/launch.json:**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Program",
      "program": "${workspaceFolder}/app.js",
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

### Sentry (Error Tracking - Gratuit tier)

**Cloud error tracking:**
- [sentry.io](https://sentry.io)
- Capture erreurs en production
- Stack traces + context
- Notifications

**Installation:**
```bash
npm install @sentry/react
```

**Integration:**
```javascript
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "https://xxx@yyy.ingest.sentry.io/zzz",
  environment: "production"
});
```

### Datadog (Monitoring complet - payant)

**Monitoring professionnel:**
- APM (Application Performance)
- Logs centralisés
- Infrastructure monitoring
- Ressource: [datadoghq.com](https://www.datadoghq.com)

**Conseil en 2026:**
**DevTools Chrome = absolument gratuit et puissant. Maîtrisez-le. Sentry pour production.**

---

## 1️⃣4️⃣ Collaboration & Communication

### Discord (Gratuit!)

**Pourquoi Discord pour devs:**
- Communities tech énormes
- Code snippets avec syntax highlighting
- Voice pour pairing sessions
- Threads pour discussions
- Bots pour intégrations

**Developer Communities:**
- [Astro Discord](https://discord.gg/grF4PQn)
- [Vue Land](https://discord.gg/vue)
- [freeCodeCamp](https://discord.gg/freecodecamp)
- [Roadmap.sh](https://discord.gg/roadmapsh)

**Installation:**
- [discord.com](https://discord.com)
- Gratuit, web + desktop

### Slack (Team communication)

**Gratuit tier limité:**
- [slack.com](https://slack.com)
- Teams use Slack pour communication
- Intégrations GitHub, etc
- Message history limité en gratuit

**Alternatives open source:**
- **Mattermost** - Slack alternative self-hosted
- **Rocket.Chat** - Communication open source
- **Zulip** - Thread-based messaging

### GitHub Discussions

**Gratuit dans chaque repo:**
- Teams discussion
- Q&A sans issues
- Announcements
- Ressource: [docs.github.com/discussions](https://docs.github.com/en/discussions)

**Conseil en 2026:**
**Discord = community. Slack = team. Utilisez les deux selon contexte.**

---

## 1️⃣5️⃣ Productivity & Documentation

### Notion (Gratuit!)

**Pourquoi Notion:**
- Notes organisées
- Databases
- Wikis
- Task management
- Gratuit personnel

**Installation:**
- [notion.so](https://www.notion.so)
- Web + apps

**Use cases:**
- Project documentation
- Learning notes
- Todo lists
- Knowledge base

### Markdown Editors

**Markdown (libre format):**
- GitHub Markdown flavored
- Support partout

**Editors:**
- VS Code (gratuit!)
- [HackMD](https://hackmd.io) - Collaborative markdown
- [Obsidian](https://obsidian.md) - Local markdown vault

### Project Management

**Gratuit options:**
- **GitHub Projects** - Intégré à GitHub
- **Trello** - Gratuit limité
- **Plane** - Open source alternative
- **Taiga** - Agile project management

**Conseil en 2026:**
**GitHub Projects = suffisant pour projets perso. Notion pour documentation personnelle.**

---

## 1️⃣6️⃣ Security Tools

### Git Secrets Prevention

**Prevent committing secrets:**

```bash
# Install git-secrets
brew install git-secrets  # Mac
# Ou Windows: https://github.com/awslabs/git-secrets

# Setup patterns
git secrets --add '.*password.*'
git secrets --add 'PRIVATE_KEY'
git secrets --add 'AWS_ACCESS_KEY'
```

### .env Files Management

**Best practice:**

```javascript
// .env (NEVER commit this)
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
JWT_SECRET=very-secret-key-12345
API_KEY=sk_live_1234567890

// .env.example (COMMIT this)
DATABASE_URL=your_database_url_here
JWT_SECRET=your_jwt_secret_here
API_KEY=your_api_key_here
```

**Load in code:**
```bash
npm install dotenv
```

```javascript
require('dotenv').config();
const dbUrl = process.env.DATABASE_URL;
```

### OWASP Security Checklist

**Must know:**
- Input validation
- SQL injection prevention
- XSS prevention
- CSRF protection
- HTTPS enforcement
- Password hashing
- Rate limiting

**Ressource:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten)
- [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org)

### Snyk (Vulnerability scanner - Gratuit!)

**Check dependencies for vulnerabilities:**

```bash
npm install -g snyk
snyk auth
snyk test
```

**Ressource:**
- [snyk.io](https://snyk.io)
- GitHub integration auto scans

**Conseil en 2026:**
**.env + dotenv = basique mais CRUCIAL. Jamais commiter secrets.**

---

## 1️⃣7️⃣ Performance Tools

### Lighthouse (Gratuit, intégré!)

**Chrome DevTools built-in:**
- F12 → Lighthouse tab
- Test Performance, Accessibility, SEO
- Get actionable recommendations

### WebPageTest (Gratuit online)

**Detailed performance analysis:**
- [webpagetest.org](https://www.webpagetest.org)
- Waterfalls, filmstrips
- Multiple location testing

### GTmetrix (Gratuit!)

**Simple performance score:**
- [gtmetrix.com](https://gtmetrix.com)
- PageSpeed + YSlow scores
- Video playback

### Jest Coverage Reporter

```bash
npm test -- --coverage
```

Génère rapports détaillés des tests.

**Conseil en 2026:**
**Lighthouse = gratuit et excellent. Utilisez-le régulièrement pour optimiser.**

---

## 📊 Stack Complet Gratuit 2026

```
┌─────────────────────────────────────────┐
│         DÉVELOPPEMENT FULL STACK        │
│            GRATUIT COMPLET              │
└─────────────────────────────────────────┘

FRONTEND
├── VS Code (Editor)
├── Node.js + npm (Runtime)
├── Vite (Builder)
├── React (Framework)
├── TypeScript (Type safety)
├── Prettier + ESLint (Quality)
├── Jest + React Testing Library (Tests)
└── Chrome DevTools (Debugging)

BACKEND
├── Express (Framework)
├── PostgreSQL (Database)
├── Prisma (ORM)
├── Jest (Tests)
├── Postman/Thunder Client (API Testing)
└── Winston (Logging)

DevOps
├── Docker + Docker Compose
├── Git + GitHub
├── GitHub Actions (CI/CD)
├── Railway ou Vercel (Deploy)
└── GitHub Projects (Management)

MONITORING
├── Sentry (Error tracking)
├── Lighthouse (Performance)
├── Chrome DevTools (Debugging)
└── logs

COLLABORATION
├── Discord (Community)
├── GitHub (Code)
└── GitHub Discussions (Decisions)

DOCS
├── GitHub README
├── Notion (Personal docs)
└── Markdown (Format)

TOTAL COST: $0 (100% Gratuit!)
```

---

## 🚀 Setup Nouvelle Machine en 2026

**30 minutes pour setup complet:**

```bash
# 1. Installer Node.js
# Télécharge depuis nodejs.org, LTS version

# 2. Vérifier installation
node --version
npm --version

# 3. Installer Git
# Windows: git-scm.com
# Mac: brew install git

# 4. Configure Git
git config --global user.name "Votre Nom"
git config --global user.email "email@example.com"

# 5. Installer Docker
# Télécharge Docker Desktop depuis docker.com

# 6. Installer VS Code
# Télécharge depuis code.visualstudio.com

# 7. Installer extensions VS Code
# Prettier, ESLint, Thunder Client, Docker

# 8. Clone un repo pour tester
git clone https://github.com/facebook/react.git

# 9. Créer premier projet
npm create vite@latest my-app -- --template react

# 10. Test Docker
docker run hello-world
```

**Vous êtes prêt!**

---

## 📚 Ressources pour apprendre les tools

### Official Documentations (Gratuit!)
- [VS Code Docs](https://code.visualstudio.com/docs)
- [Git Documentation](https://git-scm.com/doc)
- [Node.js Docs](https://nodejs.org/en/docs)
- [Docker Docs](https://docs.docker.com)
- [GitHub Docs](https://docs.github.com)

### Tutorials gratuits
- [FreeCodeCamp](https://www.freecodecamp.org) - Tous les tools
- [YouTube](https://youtube.com) - Cherchez `[tool name] tutorial 2026`
- [Dev.to](https://dev.to) - Blogs des devs

### Interactive Learning
- [GitHub Skills](https://skills.github.com) - Git + GitHub
- [Scrimba](https://scrimba.com) - Build while learning

**Conseil en 2026:**
**Les tools sont gratuits. Apprenez-les. Ils vont 10x votre productivité.**

---

## 🎯 Résumé

### Must-Have Tools (Non-negotiable)
1. **VS Code** - Editor
2. **Git + GitHub** - Version control
3. **Node.js + npm** - Runtime
4. **Docker** - Containerization
5. **Terminal** - Command line

### Should-Have (Très recommandé)
6. **Vite** - Build tool
7. **ESLint + Prettier** - Code quality
8. **Jest** - Testing
9. **Vercel/Railway** - Deployment
10. **PostgreSQL** - Database

### Nice-to-Have (Bonus)
11. **GitHub Actions** - CI/CD
12. **Sentry** - Error tracking
13. **DBeaver** - DB GUI
14. **Postman** - API testing
15. **Notion** - Documentation

### Coût Total: **$0**

---

## 💡 Conclusion

**En 2026, tout ce dont vous avez besoin est gratuit et open source.**

Les meilleurs outils:
- ✅ Gratuit
- ✅ Open source (plupart)
- ✅ Largement utilisés
- ✅ Bien documentés
- ✅ Community support

**Setup complet = 30 minutes**
**Apprentissage = Quelques heures par tool**
**Productivité += 300%**

**N'attendez plus. Installez et apprenez dès aujourd'hui!**

---

*Guide créé en février 2026*
*Tools évoluent mais les principes restent constants*
