# 🎮 IA Jeux Vidéo

IA de reconnaissance de jeux vidéo à partir d'une image.

## Fonctionnalités

- 📸 Upload d'une image
- 🤖 Analyse IA
- 🎮 Détection du jeu
- 🧩 Détection du DLC
- 🏷️ Nom complet
- 📖 Description
- 📅 Date de sortie
- 🏢 Développeur
- 🏛️ Éditeur
- 🎯 Genre
- 💻 Plateformes
- ⭐ Note Metacritic
- 📊 Niveau de confiance
- 🕘 Historique des analyses
- 🌙 Interface moderne
- 📱 Responsive

---

# Installation

Créer un environnement virtuel

Windows

```bash
python -m venv .venv
```

Linux

```bash
python3 -m venv .venv
```

Activer

Windows

```bash
.venv\Scripts\activate
```

Linux

```bash
source .venv/bin/activate
```

Installer

```bash
pip install -r requirements.txt
```

Créer un fichier

```
.env
```

à partir de

```
.env.example
```

Puis lancer

```bash
python app.py
```

---

Le site sera disponible sur

```
http://127.0.0.1:5000
```

---

# Déploiement Render

Créer un Web Service.

Render détectera automatiquement

- render.yaml
- Procfile
- requirements.txt

Aucune configuration supplémentaire.

---

# Structure

```
IA-jeux-video/

app.py

config.py

services/

templates/

static/

instance/

requirements.txt

render.yaml

Procfile

README.md
```

---

# Licence

MIT
