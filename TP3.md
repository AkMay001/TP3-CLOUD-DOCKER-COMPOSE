# TP 3 — Séance 4 : Une application multi-services avec Docker Compose

**Introduction au Cloud Computing — L3 SI (RIST & BDGL)**
**ETUDIANTE :** AKELY MAYLINE PHOEBE EDWINA
**Architecture :** API Flask + PostgreSQL 17 + stockage objet MinIO (compatible S3)
**PROFESSEUR:** Dr BAKAYOKO IBRAHIMA

> Pour chaque étape, le rapport donne la **commande**, sa **sortie** (recopiée depuis le terminal, sans la colonne des durées) et la **capture d'écran** correspondante (dossier `captures/`).
> Les mots de passe affichés sont ceux du TP .
> Les erreurs rencontrées pendant le TP sont résumées dans le tableau de la dernière section.

---

## Partie 0 — Préparer la VM

### 0.1 Sur l'hôte Windows (PowerShell)

**Commandes**

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
```

**Sortie :**

```text
PS C:\Users\HP> $env:Path += ";C:\Program Files\Oracle\VirtualBox"
PS C:\Users\HP> VBoxManage controlvm ubuntu-srv acpipowerbutton
PS C:\Users\HP> VBoxManage modifyvm ubuntu-srv --memory 3072

PS C:\Users\HP> VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage.exe: error: A NAT rule of this name already exists
VBoxManage.exe: error: Details: code E_INVALIDARG (0x80070057), component NATEngineWrap, interface INATEngine, callee IUnknown
VBoxManage.exe: error: Context: "AddRedirect(Bstr(strName).raw(), proto, Bstr(strHostIp).raw(), RTStrToUInt16(strHostPort), Bstr(strGuestIp).raw(), RTStrToUInt16(strGuestPort))" at line 2255 of file VBoxManageModifyVM.cpp

PS C:\Users\HP> VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage.exe: error: A NAT rule of this name already exists
VBoxManage.exe: error: Details: code E_INVALIDARG (0x80070057), component NATEngineWrap, interface INATEngine, callee IUnknown
VBoxManage.exe: error: Context: "AddRedirect(Bstr(strName).raw(), proto, Bstr(strHostIp).raw(), RTStrToUInt16(strHostPort), Bstr(strGuestIp).raw(), RTStrToUInt16(strGuestPort))" at line 2255 of file VBoxManageModifyVM.cpp

PS C:\Users\HP> VBoxManage startvm ubuntu-srv --type headless
Waiting for VM "ubuntu-srv" to power on...
VM "ubuntu-srv" has been successfully started.
```

![Capture 0a — commandes VBoxManage sur l'hôte](captures/00a-hote-virtualbox.png)

### 0.2 Dans la VM

**Commandes**

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

**Sortie :**

```text
etudiante@ubuntu-srv:~$ docker rm -f $(docker ps -aq) 2>/dev/null
etudiante@ubuntu-srv:~$ mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3

etudiante@ubuntu-srv:~/tp3$ docker pull postgres:17
17: Pulling from library/postgres
432ab7f977f9: Pulling fs layer
a65de9b2809c: Pulling fs layer
7f9a65935ff8: Pulling fs layer
6c3b5f763e06: Pulling fs layer
6f4b89dede4d: Pulling fs layer
7a12db1559c8: Pulling fs layer
2e0e7f86c7d2: Pulling fs layer
268b4af7faa5: Pulling fs layer
b1b95bb77635: Pulling fs layer
218b760686a5: Pulling fs layer
0fdfcc5e9fe6: Pulling fs layer
Digest: sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c
Status: Downloaded newer image for postgres:17
docker.io/library/postgres:17
etudiante@ubuntu-srv:~/tp3$ docker pull cgr.dev/chainguard/minio:lastest
Error response from daemon: failed to resolve reference "cgr.dev/chainguard/minio:lastest": cgr.dev/chainguard/minio:lastest: not found
etudiante@ubuntu-srv:~/tp3$ docker pull cgr.dev/chainguard/minio:latest
latest: Pulling from chainguard/minio
3aa7afce854a: Download complete
420d2f285234: Download complete
bfed670eaace: Pulling fs layer
5243dc7e3601: Download complete
debbaf2ab1d5: Downloading  2.097MB/12.62MB
91f8d1895212: Download complete
[...]
```

![Capture 0b — préparation du dossier et téléchargement des images](captures/00b-vm-pull.png)

### 1.1 Fichier Compose

Le fichier `docker-compose.yml` décrit trois services (`api`, `db`, `minio`) et deux volumes nommés (`db-data`, `minio-data`). Il est fourni dans le dépôt, dans sa **version finale** . La version de départ contenait les mots de passe en clair ; la seule différence est le remplacement de `app_mdp` par `${POSTGRES_PASSWORD}` et de `tp3-secret-123` par `${MINIO_ROOT_PASSWORD}`.

Points clés du fichier :

- `api` est construit depuis `./api` et publie le port 5000 ;
- `db` n'a **aucun** port publié et possède un `healthcheck` (`pg_isready`) ;
- `minio` publie uniquement la console (9001), l'API S3 (9000) reste interne ;
- `api` dépend de `db` (condition `service_healthy`) et de `minio` (condition `service_started`).

### 1.2 Lancer et observer

**Commandes**

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose up -d --build
[+] Building 19.1s (12/12) FINISHED
 => [internal] load local bake definitions
 => => reading from stdin 479B
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 195B
 => [internal] load metadata for docker.io/library/python:3.12-slim
 => [internal] load .dockerignore
 => => transferring context: 2B
 => [1/5] FROM docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d5039cffb8181c65930093
 => => resolve docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d542d5039cffb8181c65930093
 => => sha256:05e0eee5572e9c9f50408a2132590133b830a668a1cf2ff2b150f19c57707e2b 248B / 248B
 => => sha256:68bced9e0afa4479df17c3646e27c7c7e9ce9ba70c0e6c73b6826487b89037 1.29MB / 1.29MB
 => => sha256:2dc99d2d0a39fce31e37615eb4c932e16dcc4c2b0ce9993714280081b5db 12.12MB / 12.12MB
 => => extracting sha256:68bced9e0afa4479df17c3646e27c7c7e9ce9ba70c0e6c73b6826487b89037d9
 => => extracting sha256:2dc99d2d0a39fce31e37615eb4c932e16dcc4c2b0ce9993714280081b5dbe085
 => => extracting sha256:05e0eee5572e9c9f50408a2132590133b830a668a1cf2ff2b150f19c57707e2b
 => [internal] load build context
 => => transferring context: 929B
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .
 => exporting to image
 [...]
 => => naming to docker.io/library/tp3-api:latest
 => => unpacking to docker.io/library/tp3-api:latest
[+] Running 7/7
 ✔ tp3-api                Built
 ✔ Network tp3_default    Created
 ✔ Volume tp3_db-data     Created
 ✔ Volume tp3_minio-data  Created
 ✔ Container tp3-minio-1  Started
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-api-1    Started

etudiante@ubuntu-srv:~/tp3$ docker compose ps
NAME          IMAGE                             COMMAND                  SERVICE   CREATED          STATUS                    PORTS
tp3-api-1     tp3-api                           "python app.py"          api       59 seconds ago   Up 52 seconds             0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp
tp3-db-1      postgres:17                       "docker-entrypoint.s…"   db        59 seconds ago   Up 58 seconds (healthy)   5432/tcp
tp3-minio-1   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   minio     59 seconds ago   Up 58 seconds             0.0.0.0:9001->9001/tcp, [::]:9001->9001/tcp

etudiante@ubuntu-srv:~/tp3$ docker compose logs --tail 5 minio
minio-1  |
minio-1  | API: http://172.18.0.3:9000  http://127.0.0.1:9000
minio-1  | WebUI: http://172.18.0.3:9001 http://127.0.0.1:9001
minio-1  |
minio-1  | Docs: https://docs.min.io
```

![Capture 1.2a — construction de l'image de l'API](captures/12a-build.png)

![Capture 1.2b — création du réseau, des volumes et des conteneurs](captures/12b-up.png)

![Capture 1.2c — docker compose ps et logs de minio](captures/12c-ps-logs.png)

### 1.3 Réseau et résolution de noms

**Commandes**

```bash
docker network ls |grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}}{{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'),socket.gethostbyname('minio'))"
nc -zv localhost 5432
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker network ls |grep tp3
34a3eca7bd58   tp3_default   bridge    local
etudiante@ubuntu-srv:~/tp3$ docker network inspect tp3_default --format '{{range .Containers}}{{.Name}}{{.IPv4Address}}{{"\n"}}{{end}}'
tp3-api-1172.18.0.4/16
tp3-db-1172.18.0.2/16
tp3-minio-1172.18.0.3/16

etudiante@ubuntu-srv:~/tp3$ docker compose exec api python -c "import socket; print(socket.gethostbyname('db'),socket.gethostbyname('minio'))"
172.18.0.2 172.18.0.3
etudiante@ubuntu-srv:~/tp3$ nc -zv localhost 5432
nc: connect to localhost (127.0.0.1) port 5432 (tcp) failed: Connection refused
```

![Capture 1.3 — réseau, résolution DNS et test du port 5432](captures/13-reseau.png)

### 1.4 Connexion à la base et à la console MinIO

**Commande**

```bash
docker compose exec db psql -U app -d app -c "SELECT version();"
```

**Sortie :**

```text
 PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
(1 row)
```

![Capture 1.4a — résultat de SELECT version()](captures/14a-psql-version.png)

![Capture 1.4b — page de connexion de la console MinIO (127.0.0.1:9001)](captures/14b-console-minio-login.png)

### Questions

**Q1. Quels sont les noms des trois conteneurs créés ? D'où vient le préfixe `tp3` ?**

Les conteneurs s'appellent `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le nom suit le schéma `<projet>-<service>-<numéro>`. Le préfixe `tp3` est le **nom du projet Compose**, qui est par défaut le nom du dossier contenant le `docker-compose.yml` (ici `~/tp3`). Il préfixe aussi le réseau (`tp3_default`) et les volumes (`tp3_db-data`, `tp3_minio-data`). On peut le changer avec l'option `-p` ou la variable `COMPOSE_PROJECT_NAME`.

**Q2. Quelles adresses IP ont les trois services sur le réseau `tp3_default` ? À quelle adresse le nom `db` se résout-il depuis l'API ?**

Sur `tp3_default` (sous-réseau `172.18.0.0/16`) : `tp3-db-1` a l'adresse **172.18.0.2**, `tp3-minio-1` **172.18.0.3** et `tp3-api-1` **172.18.0.4**. Depuis l'API, le nom `db` se résout en **172.18.0.2**, c'est-à-dire l'adresse du conteneur `tp3-db-1` (et `minio` en 172.18.0.3).

C'est le serveur DNS interne de Docker (127.0.0.11) qui fait la résolution : sur un réseau créé par Compose, chaque service est joignable par son **nom de service**. C'est pourquoi `DATABASE_URL` contient `@db:5432` et `S3_ENDPOINT` contient `http://minio:9000`, sans jamais écrire d'adresse IP, qui peut changer à chaque recréation des conteneurs.

**Q3. Le port 5432 est-il joignable depuis la VM (`nc`) ? Pourquoi ? Est-ce un bon choix de sécurité ? Lien avec les sous-réseaux privés du cloud.**

Non : `nc -zv localhost 5432` répond **`Connection refused`**. Dans le fichier Compose, le service `db` n'a pas de section `ports`, donc rien n'est publié sur l'hôte (`docker compose ps` affiche seulement `5432/tcp`, port *exposé* mais non *publié*). Seuls les conteneurs du réseau `tp3_default` peuvent l'atteindre.

C'est un bon choix de sécurité : la base n'est accessible que par l'API, ce qui réduit la surface d'attaque (pas d'accès direct, pas de scan de port, pas de brute force du mot de passe depuis l'extérieur). C'est le même principe qu'un **sous-réseau privé** dans le cloud (VPC AWS, VNet Azure) : on place la base dans un sous-réseau sans adresse IP publique, accessible seulement depuis le sous-réseau applicatif, et on n'expose à Internet que le point d'entrée (API, load balancer).

**Q4. À quoi servent le healthcheck de `db` et la condition `service_healthy` ? Que pourrait-il se passer sans eux ?**

Le `healthcheck` exécute `pg_isready` toutes les 5 s pour savoir si PostgreSQL **accepte réellement des connexions**. Un conteneur « démarré » n'est pas forcément « prêt » : PostgreSQL met quelques secondes à initialiser son répertoire de données au premier lancement. La condition `service_healthy` dans `depends_on` retarde le démarrage de l'API jusqu'à ce que la base soit déclarée `healthy` (on le voit sur la capture 1.2b : `tp3-db-1 Healthy` avant `tp3-api-1 Started`).

Sans eux, Compose lancerait l'API dès que le conteneur `db` existe. L'API pourrait alors tenter de se connecter à une base pas encore prête, obtenir « connection refused » et planter ou redémarrer en boucle.

---

## Partie 2 — Vérifier la persistance

### 2.1 et 2.2 — Créer une table, puis `docker compose down` (sans `-v`)

**Commandes**

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM  test;"
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
CREATE TABLE
INSERT 0 1
etudiante@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM  test;"
     msg
-------------
 bonjour TP3
(1 row)

etudiante@ubuntu-srv:~/tp3$ docker compose down
[+] Running 4/4
 ✔ Container tp3-api-1    Removed
 ✔ Container tp3-db-1     Removed
 ✔ Container tp3-minio-1  Removed
 ✔ Network tp3_default    Removed
etudiante@ubuntu-srv:~/tp3$ docker compose ps -a
NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS
etudiante@ubuntu-srv:~/tp3$ docker volume ls | grep tp3
local     tp3_db-data
local     tp3_minio-data
etudiante@ubuntu-srv:~/tp3$ docker compose up -d
[+] Running 4/4
 ✔ Network tp3_default    Created
 ✔ Container tp3-minio-1  Started
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-api-1    Started
etudiante@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
     msg
-------------
 bonjour TP3
(1 row)
```

![Capture 2.1 et 2.2a — création de la table, down, ps -a, volumes conservés, up](captures/21-22a-table-down.png)

![Capture 2.2b — après le up : la ligne est toujours là](captures/22b-up-select-inspect-du.png)

### 2.3 Emplacement physique d'un volume

**Commandes**

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
/var/lib/docker/volumes/tp3_db-data/_data
etudiante@ubuntu-srv:~/tp3$ sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')

[sudo] Mot de passe de etudiante :
Désolé, essayez de nouveau.
[sudo] Mot de passe de etudiante :
47M     /var/lib/docker/volumes/tp3_db-data/_data
etudiante@ubuntu-srv:~/tp3$ docker system df -v | grep tp3
tp3-api     latest   5d88c28f52f5   8 minutes ago   273MB   0B   273.4MB   1
1eca2239ed6a   tp3-api                           "python app.py"          0   1.44MB   3 minutes ago   Up 3 minutes             tp3-api-1
14ec0c2f5852   postgres:17                       "docker-entrypoint.s…"   1   20.5kB   3 minutes ago   Up 3 minutes (healthy)   tp3-db-1
f1922634a55e   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   1   20.5kB   3 minutes ago   Up 3 minutes             tp3-minio-1
tp3_minio-data   1   27.13kB
tp3_db-data      1   48.49MB
```

![Capture 2.3a — point de montage, taille du volume (du) et début de docker system df -v](captures/22b-up-select-inspect-du.png)

![Capture 2.3b — taille des volumes dans docker system df -v](captures/23-df-et-down-v.png)

### 2.4 `docker compose down -v`

**Commandes**

```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose down -v
[+] Running 6/6
 ✔ Container tp3-api-1     Removed
 ✔ Container tp3-db-1      Removed
 ✔ Container tp3-minio-1   Removed
 ✔ Network tp3_default     Removed
 ✔ Volume tp3_minio-data   Removed
 ✔ Volume tp3_db-data      Removed
etudiante@ubuntu-srv:~/tp3$ docker compose up -d
[+] Running 6/6
 ✔ Network tp3_default     Created
 ✔ Volume tp3_db-data      Created
 ✔ Volume tp3_minio-data   Created
 ✔ Container tp3-minio-1   Started
 ✔ Container tp3-db-1      Healthy
 ✔ Container tp3-api-1     Started
etudiante@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
ERROR:  relation "test" does not exist
LINE 1: SELECT * FROM test;
                      ^
```bash
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Capture 2.4a — docker compose down -v (bas de la capture)](captures/23-df-et-down-v.png)

![Capture 2.4b — up puis la table a disparu](captures/24-down-v-select.png)

### Questions

**Q1. Tableau : qu'est-il arrivé après `down` puis `down -v` ?**

| Élément | `docker compose down` | `docker compose down -v` |
| --- | --- | --- |
| Conteneurs (`tp3-api-1`, `tp3-db-1`, `tp3-minio-1`) | Supprimés | Supprimés |
| Réseau `tp3_default` | Supprimé | Supprimé |
| Volumes (`tp3_db-data`, `tp3_minio-data`) | **Conservés** (visibles avec `docker volume ls`) | **Supprimés** |
| Ligne `bonjour TP3` | **Conservée** (retrouvée après `up`) | **Perdue** (`relation "test" does not exist`) |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Équivalent cloud d'un volume attaché à un serveur ?**

Les données sont dans un volume Docker nommé `tp3_db-data`, stocké sur le disque de la VM, dans le dossier `/var/lib/docker/volumes/tp3_db-data/_data` (point de montage donné par `docker volume inspect`). Il occupe environ **47 Mo** d'après `du -sh` (48,49 Mo d'après `docker system df -v`). Dans le conteneur, il est monté sur `/var/lib/postgresql/data`. Les données sont donc indépendantes du cycle de vie du conteneur.

L'équivalent cloud d'un volume attaché à un serveur est le **stockage bloc** : Amazon EBS, Azure Managed Disks, Google Persistent Disk. Il se comporte comme un disque dur virtuel qui survit à l'arrêt ou à la suppression de la machine.

**Q3. Pourquoi ne faut-il jamais lancer `down -v` sur un serveur de production sans sauvegarde ?**

Parce que `down -v` supprime définitivement les volumes, donc **toutes les données** (base, fichiers), sans corbeille ni confirmation. Sans sauvegarde, la perte est irréversible, comme on l'a vu avec la table `test`.

---

## Partie 3 — Brancher l'API sur la base et le stockage

L'API 2.0 (`api/app.py`) stocke le **fichier** dans le bucket MinIO et sa **description** (nom, clé, taille, date) dans PostgreSQL. Elle crée la table et le bucket au démarrage. Les dépendances (`flask`, `psycopg[binary]`, `boto3`) sont dans `api/requirements.txt`, et le `Dockerfile` est celui du TP 2.

### 3.1 Dépendances et code

Les fichiers `api/requirements.txt` et `api/app.py` sont fournis dans le dépôt.

### 3.2 Reconstruire l'API et vérifier

**Commandes**

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose up -d --build api
[+] Building 1.4s (12/12) FINISHED
 => [internal] load local bake definitions
 => => reading from stdin 479B
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 195B
 => [internal] load metadata for docker.io/library/python:3.12-slim
 => [internal] load .dockerignore
 => => transferring context: 2B
 => [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f0f5
 => => resolve docker.io/library/python:3.12-slim@sha256:5b5fe805d367f0f5
 => [internal] load build context
 => => transferring context: 185B
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => CACHED [5/5] COPY . .
 => exporting to image
 [...]
 => => naming to docker.io/library/tp3-api:latest
 [...]
 ✔ Container tp3-api-1  Started

etudiante@ubuntu-srv:~/tp3$ docker compose logs api | head -n 5
api-1  | Base et stockage prêts
api-1  |  * Serving Flask app 'app'
api-1  |  * Debug mode: off
api-1  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
api-1  |  * Running on all addresses (0.0.0.0)
etudiante@ubuntu-srv:~/tp3$ curl -s http://localhost:5000
{"binome":"NOM1-NOM2","message":"API fil rouge","version":"2.0"}
etudiante@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/sante
{"base":"ok","stockage":"ok"}
```

![Capture 3.2a — reconstruction de l'API](captures/32a-build-api.png)

![Capture 3.2b — logs, / et /sante, puis dépôts de fichiers](captures/32b-api-sante-fichiers.png)

### 3.3 Dépôt, liste et lecture de fichiers

**Commandes**

```bash
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
{"cle":"ddc32250f4da44b0afe4dc30cbcb42ed-releve.txt","id":2,"nom":"releve.txt","taille":25}
etudiante@ubuntu-srv:~/tp3$ curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
{"cle":"f38b620c3f804b55809b70b837076926-hostname","id":3,"nom":"hostname","taille":11}
etudiante@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/fichiers
[{"cle":"8a064be328b845f6a232677a4bcbed4e-releve.txt","depose_le":"2026-12-02T20:11:21.077228","id":1,"nom":"releve.txt","taille":25},{"cle":"ddc32250f4da44b0afe4dc30cbcb42ed-releve.txt","depose_le":"2026-12-02T20:12:19.348232","id":2,"nom":"releve.txt","taille":25},{"cle":"f38b620c3f804b55809b70b837076926-hostname","depose_le":"2026-12-02T20:13:37.400947","id":3,"nom":"hostname","taille":11}]
etudiante@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/fichiers/1
Relevé de notes fictifs
etudiante@ubuntu-srv:~/tp3$ curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
{"erreur":"champ 'fichier' manquant"}
```

![Capture 3.3a — dépôts (suite de la capture 3.2b)](captures/32b-api-sante-fichiers.png)

![Capture 3.3b — liste, lecture du fichier 1, erreur volontaire et requête psql](captures/33-fichiers-psql.png)

### 3.4 Vérification des deux côtés

**Commande**

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
 id |    nom     |                     cle                     | taille
----+------------+---------------------------------------------+--------
  1 | releve.txt | 8a064be328b845f6a232677a4bcbed4e-releve.txt |     25
  2 | releve.txt | ddc32250f4da44b0afe4dc30cbcb42ed-releve.txt |     25
  3 | hostname   | f38b620c3f804b55809b70b837076926-hostname   |     11
(3 rows)
```

![Capture 3.4a — lignes dans PostgreSQL (bas de l'image)](captures/33-fichiers-psql.png)

![Capture 3.4b — bucket `fichiers` dans la console MinIO (Object Browser)](captures/34-minio-bucket.png)

### 3.5 Dépôt d'une image depuis Windows

**Commande**

```powershell
curl.exe -F "fichier=@$HOME\Pictures\image.jpeg" http://127.0.0.1:5000/fichiers
```

**Sortie :**

```text
PS C:\Users\HP> curl.exe -F "fichier=@$HOME\Pictures\image.jpeg" http://127.0.0.1:5000/fichiers
{"cle":"2c08bf74e6374db186c5f176d300520c-image.jpeg","id":5,"nom":"image.jpeg","taille":25858}
```

![Capture 3.5a — dépôt de l'image depuis PowerShell](captures/35a-upload-windows.png)

![Capture 3.5b — image affichée dans le navigateur (http://127.0.0.1:5000/fichiers/5)](captures/35b-image-navigateur.png)

### Questions

**Q1. Pourquoi l'API ajoute-t-elle un `uuid4` devant le nom du fichier ? Que se passerait-il si deux étudiants déposaient chacun un `photo.jpg` ?**

Dans un bucket S3, la **clé** identifie l'objet de façon unique. Le préfixe aléatoire `uuid4` garantit une clé unique pour chaque dépôt. Sans lui, la clé serait simplement `photo.jpg` : le second dépôt **écraserait** silencieusement le premier (`put_object` remplace l'objet existant). Le premier étudiant perdrait sa photo, et les deux lignes de la base pointeraient vers le même objet, qui contiendrait la photo du second.

Nos propres données le montrent : `releve.txt` a été déposé deux fois (id 1 et id 2) et les deux dépôts ont des clés différentes (`8a064be3…-releve.txt` et `ddc32250…-releve.txt`), donc deux objets distincts dans le bucket. Le nom d'origine reste conservé dans la colonne `nom` de la base.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO pour un même fichier ? Pourquoi ne pas stocker directement le fichier dans la base ?**

- **PostgreSQL** contient les **métadonnées** : `id`, `nom` d'origine, `cle` de l'objet, `taille` et `depose_le`.
- **MinIO** contient le **contenu binaire** du fichier, rangé dans le bucket `fichiers` sous la clé `cle` (capture 3.4b : les noms d'objets sont les clés de la base).

Il vaut mieux ne pas mettre les fichiers dans la base : les données binaires volumineuses la font grossir, ralentissent les requêtes, les sauvegardes et la réplication, et chargent une ressource coûteuse et difficile à faire évoluer. Le stockage objet est conçu pour cela : peu cher, quasi illimité, très durable, et accessible directement en HTTP. Chaque outil fait ce qu'il fait le mieux : la base gère les données structurées et requêtables, le stockage objet gère les fichiers.

**Q3. Quelles lignes changer dans le code pour utiliser Amazon S3 au lieu de MinIO ? Et dans le fichier Compose ?**

*Dans le code* (`api/app.py`), uniquement la création du client `boto3` :

- `endpoint_url=os.environ["S3_ENDPOINT"]` : à supprimer (ou rendre optionnel avec `os.environ.get`), car boto3 utilise alors par défaut les endpoints AWS ;
- `region_name="us-east-1"` : à remplacer par la vraie région du bucket (ex. `eu-west-3`).

Le reste (`put_object`, `get_object`, `head_bucket`) ne change pas, car MinIO parle l'API S3.

*Dans le fichier Compose* :

- supprimer le service `minio` et le volume `minio-data` ;
- retirer `S3_ENDPOINT` (ou le vider) dans le service `api` ;
- mettre dans `S3_ACCESS_KEY` / `S3_SECRET_KEY` les identifiants AWS (idéalement un rôle IAM plutôt que des clés) et dans `S3_BUCKET` le nom du vrai bucket (unique mondialement) ;
- supprimer `depends_on: minio`.

**Q4. L'API attend la base et le stockage au démarrage (`initialiser`). Pourquoi est-ce nécessaire même avec `depends_on` ?**

Parce que `depends_on` ne garantit pas la même chose pour les deux services :

- pour `minio`, la condition est seulement `service_started` : Compose attend que le **conteneur soit lancé**, pas que MinIO **accepte des requêtes S3**. MinIO peut mettre quelques secondes à être prêt, et l'API risquerait de planter en créant le bucket ;
- pour `db`, `service_healthy` couvre le démarrage, mais pas une indisponibilité ultérieure ou un redémarrage de la base.

La boucle de réessai (30 tentatives, 2 s d'intervalle) rend l'API **robuste** : elle ne dépend pas de l'ordre de démarrage. De plus, `depends_on` est une fonction de Compose : en production dans le cloud (Kubernetes, services managés), elle n'existe pas, et chaque application doit tolérer l'absence temporaire de ses dépendances.

---

## Partie 4 — Sortir les secrets et nettoyer

### 1. Créer `.env` et l'exclure de Git

**Commandes**

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
etudiante@ubuntu-srv:~/tp3$ chmod 600 .env
etudiante@ubuntu-srv:~/tp3$ echo ".env" >> .gitignore
```

![Capture 4.1 — création du .env, droits 600 et ajout au .gitignore](captures/41-env.png)

### 2. Remplacer les mots de passe par des références dans `docker-compose.yml`, vérifier et relancer

Dans `docker-compose.yml`, `app_mdp` est remplacé par `${POSTGRES_PASSWORD}` (dans `DATABASE_URL` et `POSTGRES_PASSWORD`) et `tp3-secret-123` par `${MINIO_ROOT_PASSWORD}` (dans `S3_SECRET_KEY` et `MINIO_ROOT_PASSWORD`).

**Commandes**

```bash
nano docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
7:      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
10:      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
21:      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
36:      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
etudiante@ubuntu-srv:~/tp3$ docker compose config | grep -n 'PASSWORD\|SECRET'
20:      S3_SECRET_KEY: tp3-secret-123
31:      POSTGRES_PASSWORD: app_mdp
55:      MINIO_ROOT_PASSWORD: tp3-secret-123
etudiante@ubuntu-srv:~/tp3$ docker compose up -d && curl -s http://localhost:5000/sante
[+] Running 4/4
 ✔ Network tp3_default    Created
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-minio-1  Started
 ✔ Container tp3-api-1    Started
```

![Capture 4.2 — grep, docker compose config, up -d, puis down (4.3)](captures/42b-corrige-config-up-down.png)

**Commentaire :**

- Le `grep` sur `docker-compose.yml` montre que les quatre emplacements utilisent des références : `DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app` (ligne 7), `S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}` (ligne 10), `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` (ligne 21) et `MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}` (ligne 36). Plus aucun mot de passe n'est en clair dans le fichier.
- `docker compose config` affiche les mêmes variables **résolues** depuis le `.env` : `S3_SECRET_KEY: tp3-secret-123`, `POSTGRES_PASSWORD: app_mdp` et `MINIO_ROOT_PASSWORD: tp3-secret-123`. Compose a donc bien lu le `.env`.
- `docker compose up -d` recrée le réseau et les trois conteneurs (`tp3-db-1` `Healthy`, `tp3-minio-1` et `tp3-api-1` `Started`). Le `curl` lancé juste après n'affiche rien : l'API venait d'être recréée et n'avait probablement pas encore terminé son initialisation (elle attend la base et MinIO avant de répondre).
- Le bas de la capture montre l'arrêt avec `docker compose down` et les deux volumes conservés (étape 4.3).

Les valeurs du `.env` sont identiques aux anciennes : PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la **première création** du volume, donc changer la valeur après coup ferait échouer l'authentification de l'API.

### 3. Arrêter l'application en gardant les volumes, pour la séance 6

**Commandes**

```bash
docker compose down
docker volume ls | grep tp3
```

**Sortie :**

```text
etudiante@ubuntu-srv:~/tp3$ docker compose down
[+] Running 4/4
 ✔ Container tp3-api-1    Removed
 ✔ Container tp3-minio-1  Removed
 ✔ Container tp3-db-1     Removed
 ✔ Network tp3_default    Removed
etudiante@ubuntu-srv:~/tp3$ docker volume ls | grep tp3
local     tp3_db-data
local     tp3_minio-data
```

![Capture 4.3 — down sans -v, les volumes sont conservés](captures/43-down-volumes.png)

### Réponses aux questions de la partie 4

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu de la machine ou seulement du dépôt Git ?**

La commande `docker compose config` affiche le mot de passe réel en clair (**`app_mdp`**) à la place de `${POSTGRES_PASSWORD}`, car Docker Compose lit automatiquement le fichier `.env` local pour résoudre les variables avant de lancer les conteneurs. **Le secret n'a donc pas disparu de la machine locale** (il reste stocké dans `.env` avec des permissions restreintes `chmod 600`), **mais il a bien disparu du dépôt Git** grâce au fichier `.gitignore`, ce qui évite d'exposer les mots de passe dans le code source partagé.

**Q2. Citez deux solutions plus sûres qu'un fichier `.env` pour gérer des secrets dans le cloud (pensez aux services managés).**

1. **Un gestionnaire de secrets cloud managé (*Secrets Manager*)**, tel qu'**AWS Secrets Manager**, **Azure Key Vault** ou **Google Cloud Secret Manager**, qui chiffre, centralise et fournit les secrets à l'application au démarrage, avec un contrôle d'accès et un journal des accès.
2. **Un coffre-fort dédié comme HashiCorp Vault** (ou les **Docker Swarm / Kubernetes Secrets**, à condition d'activer le chiffrement au repos), qui assure en plus la **rotation automatique** des mots de passe et un contrôle d'accès granulaire.

---

## Récapitulatif des erreurs rencontrées

| # | Partie | Erreur | Cause | Correction |
| --- | --- | --- | --- | --- |
| 1 | 0 | `A NAT rule of this name already exists` (minio, api) | Les redirections de ports existaient déjà sur la VM | Aucune : règles déjà en place, VM démarrée normalement |
| 2 | 0 | `failed to resolve reference ... minio:lastest ... not found` | Faute de frappe dans le tag (`lastest`) | `docker pull cgr.dev/chainguard/minio:latest` |
| 3 | 1 | `yaml: line 1 / line 2: did not find expected key` | Syntaxe YAML incorrecte (indentation) dans les premières lignes du fichier collé | Inspection avec `sed -n '1,5l'` et `repr()`, puis réindentation dans `nano` (2 espaces par niveau) |
| 4 | 1 | `services.volumes additional properties 'minio-data', 'db-data' not allowed` | Section `volumes:` indentée sous `services:` (lue comme un service) | `volumes:` remis en colonne 0, puis `docker compose config -q` sans erreur |
| 5 | 2 | `[sudo] ... Désolé, essayez de nouveau.` | Mot de passe `sudo` mal saisi | Nouvelle saisie, `du -sh` renvoie `47M` |
| 6 | 4 | `DATABASE_URL` et `S3_SECRET_KEY` encore en clair dans `docker-compose.yml` (vu avec le `grep`) | Seuls 2 des 4 emplacements avaient été remplacés par des `${...}` | Remplacer aussi `app_mdp` dans `DATABASE_URL` et `tp3-secret-123` dans `S3_SECRET_KEY`, puis refaire le `grep` |

---

## Livrables du dépôt

```text
.
├── TP3.md
├── docker-compose.yml
├── .gitignore
├── captures/
└── api/
    ├── Dockerfile
    ├── app.py
    └── requirements.txt
```

Le fichier `.env` est volontairement **absent** du dépôt (listé dans `.gitignore`).
