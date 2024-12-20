# Installation et configuration
Suivez ces étapes pour installer et configurer le projet localement.

## **Prérequis**
1. **Node.js** (v16+)
2. **PostgreSQL** (v13+)
3. **Docker** (facultatif)

## **Etape d'installation**
1. Clonez ce dépôt:
   ```bash
   git clone https://github.com/Syllstars/jariam.git
   ```
3. Installer les dépendances
   ```bash
   npm install
   ```
5. Configurer votre fichier .env
   ```Env
   DB_HOST=localhost
   DB_USER=postgres
   DB_PASSWORD=<your password>
   DB_NAME=jariam_db
   ```
7. Démarrer l'application
   ```bash
   npm run dev
   ```
L'application sera accessible à l'adresse suivante : http://localhost:3000