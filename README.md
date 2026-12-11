# Annuaire de Contacts — Mini-Projet DevOps

Application web développée avec **Python (Flask)** permettant de gérer un annuaire de contacts avec persistance dans un fichier `contacts.csv`, conteneurisée avec **Docker** et automatisée via **GitHub Actions** et **GHCR**.

---

## Architecture & Technologies
- **Backend** : Python 3.11, Flask
- **Persistance** : Fichier CSV (`contacts.csv`) monté via un volume Docker
- **Tests automatisés** : Pytest (`test_app.py`)
- **Conteneurisation** : Docker (`Dockerfile`)
- **CI/CD & Registre** : GitHub Actions (`.github/workflows/ci-cd.yml`) & GitHub Container Registry (GHCR)

---

## Exécution en local avec Docker

1. **Construire l'image Docker :**
   ```bash
   docker build -t annuaire-contacts:local .
