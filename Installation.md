# Guide d'Installation

Anonyfiles est modulaire. Vous pouvez l'installer via Docker (recommandé pour tester rapidement) ou localement pour le développement et l'usage intensif.

## ⚡ Méthode Rapide : Docker

C'est la méthode la plus simple pour lancer l'API sans gérer les dépendances Python.

```bash
docker build -t anonyfiles . && docker run -p 8000:8000 anonyfiles