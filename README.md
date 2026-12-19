# TP 3 — Application multi-services avec Docker Compose

ETUDIANTE: AKELY MAYLINE PHOEBE EDWINQ
Cours : Introduction au Cloud Computing — L3 SI (RIST & BDGL)

Application de trois services orchestrés par Docker Compose :

| Service | Image | Rôle | Port publié |
| --- | --- | --- | --- |
| `api` | construite depuis `./api` (Flask) | dépôt, liste et lecture de fichiers | 5000 |
| `db` | `postgres:17` | métadonnées des fichiers (nom, clé, taille, date) | aucun (réseau interne) |
| `minio` | `cgr.dev/chainguard/minio` | stockage objet compatible S3 (contenu des fichiers) | 9001 (console) |

Le **compte rendu complet** (commandes, captures, erreurs rencontrées et réponses aux questions) est dans [`TP3.md`](TP3.md).

## Contenu du dépôt

```text
.
├── README.md
├── TP3.md                # compte rendu
├── docker-compose.yml    # description des trois services et des volumes
├── .gitignore            # exclut le fichier .env
├── captures/             # captures d'écran du compte rendu
└── api/
    ├── Dockerfile
    ├── app.py
    └── requirements.txt
```

Le fichier `.env` (mots de passe) n'est **pas** versionné.

## Lancer l'application

Prérequis : Docker et Docker Compose.

1. Créer le fichier `.env` à la racine (il est ignoré par Git) :

   ```bash
   cat > .env <<'EOF'
   POSTGRES_PASSWORD=app_mdp
   MINIO_ROOT_PASSWORD=tp3-secret-123
   EOF
   chmod 600 .env
   ```

2. Démarrer les services :

   ```bash
   docker compose up -d --build
   ```

3. Vérifier :

   ```bash
   docker compose ps
   curl -s http://localhost:5000/sante
   ```

## Utiliser l'API

| Méthode | Route | Description |
| --- | --- | --- |
| GET | `/` | informations sur l'API |
| GET | `/sante` | état de la base et du stockage |
| POST | `/fichiers` | dépôt d'un fichier (champ `fichier`) |
| GET | `/fichiers` | liste des fichiers déposés |
| GET | `/fichiers/<id>` | contenu d'un fichier |

```bash
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
```

La console MinIO est disponible sur `http://localhost:9001` (utilisateur `tp3admin`, mot de passe : valeur de `MINIO_ROOT_PASSWORD`).

## Arrêter

```bash
docker compose down      # supprime les conteneurs, conserve les données (volumes)
docker compose down -v   # supprime aussi les volumes : toutes les données sont perdues
```
