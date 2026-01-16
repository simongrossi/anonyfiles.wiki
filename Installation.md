# Guide d'Installation

Anonyfiles est conçu pour être modulaire. Vous pouvez l'installer de plusieurs façons selon vos besoins :
1. **Docker** : Pour tester l'API sans rien installer.
2. **Standard (Pip)** : Pour utiliser la CLI ou développer.
3. **Interface Graphique (GUI)** : Pour une utilisation bureautique.

---

## 🐳 Méthode Rapide : Docker (API)

C'est la méthode la plus simple pour lancer l'API REST sans gérer les dépendances Python sur votre machine.

### Lancement en une commande
```bash
docker build -t anonyfiles . && docker run -p 8000:8000 anonyfiles

Une fois le conteneur lancé :

Documentation API (Swagger) : [http://localhost:8000/docs](https://www.google.com/search?q=http://localhost:8000/docs)

API Root : [http://localhost:8000](https://www.google.com/search?q=http://localhost:8000)

🛠️ Installation Standard (CLI & Core)
Cette méthode installe le cœur (anonyfiles_core) et l'outil en ligne de commande (anonyfiles_cli).

1. Prérequis

Python 3.11+ (Recommandé).

pip (Gestionnaire de paquets Python).

(Optionnel) venv pour isoler l'environnement.

2. Clonage du projet

Bash
git clone [https://github.com/simongrossi/anonyfiles.git](https://github.com/simongrossi/anonyfiles.git)
cd anonyfiles
3. Installation des dépendances

Vous pouvez installer le projet en mode éditable :

Bash
pip install -e .
Ou installer les dépendances figées (recommandé pour la stabilité) :

Bash
pip install -r requirements.txt
Note : Le fichier requirements.txt à la racine installe les dépendances nécessaires pour le Core, la CLI et l'API.

4. Téléchargement du modèle de langue (Indispensable)

Anonyfiles utilise spaCy pour la reconnaissance d'entités (NER). Vous devez télécharger le modèle français :

Bash
python -m spacy download fr_core_news_md
(Si vous rencontrez des erreurs de permissions, essayez avec sudo ou vérifiez que votre environnement virtuel est bien activé).

5. Vérification

Vérifiez que la CLI est correctement installée :

Bash
anonyfiles-cli --help
🖥️ Installation de l'Interface Graphique (GUI)
L'interface graphique nécessite des outils supplémentaires pour être compilée (Rust et Node.js).

Prérequis GUI

Node.js (v18+) & npm/yarn.

Rust & Cargo (Voir [guide d'installation Rust](https://www.rust-lang.org/tools/install)).

Avoir installé la CLI Python (voir section précédente) et s'assurer qu'elle est accessible dans le PATH.

Installation et Lancement

Allez dans le dossier GUI :

Bash
cd anonyfiles_gui
Installez les dépendances JavaScript :

Bash
npm install
Lancez l'application en mode développement :

Bash
npm run tauri dev
⚙️ Scripts d'Automatisation (Environnements de Dev)
Pour les développeurs, le projet fournit des scripts pour créer et gérer des environnements virtuels isolés (env-cli, env-api, env-gui).

🐧 Linux / macOS (Makefile)

Utilisez le Makefile à la racine pour automatiser l'installation.

Installation complète (setup) : Crée les environnements virtuels et installe toutes les dépendances.

Bash
make setup
Lancer l'API :

Bash
make api
Lancer un test CLI :

Bash
make cli
Nettoyage :

Bash
make clean
Utilisateurs Debian/Ubuntu : Si vous n'avez pas Python/Pip installés, vous pouvez lancer sudo make install-deps-debian au préalable.

🪟 Windows (PowerShell)

Utilisez le script anonyfiles.ps1 à la racine.

Installation (Setup) :

PowerShell
./anonyfiles.ps1 -action setup
Lancer l'API :

PowerShell
./anonyfiles.ps1 -action api
Lancer la CLI :

PowerShell
./anonyfiles.ps1 -action cli
📦 Déploiement API (Production)
Pour déployer l'API sur un serveur (via Systemd, Docker ou Railway), consultez le dossier deploy/ du projet.

Service Systemd (Linux)

Un fichier exemple deploy/anonyfiles-api.service est fourni.

Copiez le fichier dans /etc/systemd/system/.

Configurez les variables d'environnement (User, Chemins).

Activez le service : systemctl enable --now anonyfiles-api.

Variables d'environnement principales

ANONYFILES_JOBS_DIR : Dossier de stockage des jobs (défaut: jobs/).

ANONYFILES_CORS_ORIGINS : Origines autorisées pour l'API (ex: http://localhost:3000).