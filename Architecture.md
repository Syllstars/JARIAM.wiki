# Architecture du Projet

Ce projet suit une architecture modulaire pour assurer une séparation claire des responsabilités.

## Structure des dossiers
```plaintext
JARIAM/
├── src/                # Code source principal
│   ├── controllers/    # Logique métier
│   ├── routes/         # Définition des routes API
│   ├── models/         # Modèles de données Sequelize
│   ├── services/       # Services réutilisables (authentifications, etc.)
├── public/             # Fichiers statiques pour le frontend
│   ├── js/
│   ├── css/
│   ├── images/
├── db_setup/           # Fichier d'initialisation de la base de données
├── package.json
├── README.md
```

## Schémas de base de données
### Utilisateurs
- `id` : Clé primaire.
- `name` : Nom de l'utilisateur.
- `email` : adresse email unique.
- `password` : Mot de passe crypté.

### Flux de traitement
1. Un requête arrive sur le serveur via une route définie.
2. Le middleware applique les validations nécessaires.
3. Le contrôleur exécute la logique métier et intéragit avec la base de données.
4. Une réponse est envoyée au client.