# Atelier HDFS — Section 21 : Exercice de synthèse

**Auteur** : Idriss Essadik
**Date** : 2026-06-29
**Cluster** : Apache Hadoop 3.4.3 (1 NameNode + 5 DataNodes, Docker Compose)

---

## 21.4.1 — Commandes utilisées

### Démarrage du cluster
```bash
cd /Users/idrissessadik/Documents/Big_data/HDFS
docker compose up -d namenode datanode1 datanode2 datanode3 datanode4 datanode5
docker compose exec namenode bash
```

### Tâche 1 — Créer le dossier `/exercice`
```bash
hdfs dfs -mkdir /exercice
```

### Tâche 2 — Créer les sous-dossiers
```bash
hdfs dfs -mkdir /exercice/raw /exercice/archive /exercice/export
```

### Tâche 3 — Créer `clients.csv` localement
```bash
cat > /tmp/clients.csv <<'EOF'
id_client,nom,ville,pays
1,Ahmed,Casablanca,Maroc
2,Fatima,Rabat,Maroc
3,Youssef,Fes,Maroc
4,Sara,Marrakech,Maroc
EOF
```

### Tâche 4 — Envoyer `clients.csv` dans `/exercice/raw`
```bash
hdfs dfs -put /tmp/clients.csv /exercice/raw/
```

### Tâche 5 — Lire le fichier depuis HDFS
```bash
hdfs dfs -cat /exercice/raw/clients.csv
```

### Tâche 6 — Copier vers `/exercice/archive`
```bash
hdfs dfs -cp /exercice/raw/clients.csv /exercice/archive/
```

### Tâche 7 — Télécharger depuis HDFS vers le système local
```bash
mkdir -p /tmp/export
hdfs dfs -get /exercice/raw/clients.csv /tmp/export/
```

### Tâche 8 — Afficher la taille avec `du -h`
```bash
hdfs dfs -du -h /exercice/raw
```
Résultat :
```
114  342  /exercice/raw/clients.csv
```
- Colonne 1 = taille logique (114 B)
- Colonne 2 = taille stockée sur le cluster (114 × 3 = 342 B, car réplication = 3)

### Tâche 9 — Vérifier les blocs avec `fsck`
```bash
hdfs fsck /exercice/raw/clients.csv -files -blocks -locations
```

### Tâche 10 — Modifier le facteur de réplication à 3
```bash
# Démonstration : baisser à 2 puis remonter à 3 pour observer le changement
hdfs dfs -setrep -w 2 /exercice/raw/clients.csv
hdfs dfs -setrep -w 3 /exercice/raw/clients.csv
```

---

## 21.4.2 — Capture de l'interface web du NameNode

URL : http://localhost:9870/dfshealth.html#tab-overview

![Interface web du NameNode — vue Overview](./NameNode.png)

---

## 21.4.3 — Résultat de `hdfs dfs -ls -R /exercice`

```
drwxr-xr-x   - hadoop supergroup          0 2026-06-29 22:20 /exercice/archive
-rw-r--r--   3 hadoop supergroup        114 2026-06-29 22:20 /exercice/archive/clients.csv
drwxr-xr-x   - hadoop supergroup          0 2026-06-29 22:19 /exercice/export
drwxr-xr-x   - hadoop supergroup          0 2026-06-29 22:19 /exercice/raw
-rw-r--r--   3 hadoop supergroup        114 2026-06-29 22:19 /exercice/raw/clients.csv
```

Lecture des colonnes :
- `drwxr-xr-x` / `-rw-r--r--` — permissions POSIX (dossier vs fichier)
- `3` — **facteur de réplication** (sans objet pour un dossier, donc `-`)
- `hadoop supergroup` — propriétaire et groupe
- `114` — taille en octets
- Date et chemin

---

## 21.4.4 — Résultat de `hdfs fsck /exercice/raw/clients.csv -files -blocks -locations`

```
FSCK started by hadoop (auth:SIMPLE) from /192.168.144.3 for path /exercice/raw/clients.csv at Mon Jun 29 22:22:23 UTC 2026

/exercice/raw/clients.csv 114 bytes, replicated: replication=3, 1 block(s):  OK
0. BP-1669201202-192.168.144.3-1782771519750:blk_1073741825_1001 len=114 Live_repl=3
   [DatanodeInfoWithStorage[192.168.144.4:9866,DS-45a96285-264d-40b5-8e3d-54e61a6fca05,DISK],
    DatanodeInfoWithStorage[192.168.144.2:9866,DS-7eb2e1f5-a6c8-45be-9d81-5ec037a2a8be,DISK],
    DatanodeInfoWithStorage[192.168.144.7:9866,DS-e8b88f13-f60d-4f70-afbf-0584f6b4a3b3,DISK]]

Status: HEALTHY
 Number of data-nodes:           5
 Number of racks:                1
 Total dirs:                     0
 Total symlinks:                 0

Replicated Blocks:
 Total size:                     114 B
 Total files:                    1
 Total blocks (validated):       1 (avg. block size 114 B)
 Minimally replicated blocks:    1 (100.0 %)
 Over-replicated blocks:         0 (0.0 %)
 Under-replicated blocks:        0 (0.0 %)
 Mis-replicated blocks:          0 (0.0 %)
 Default replication factor:     3
 Average block replication:      3.0
 Missing blocks:                 0
 Corrupt blocks:                 0
 Missing replicas:               0 (0.0 %)
 Blocks queued for replication:  0

FSCK ended at Mon Jun 29 22:22:23 UTC 2026 in 6 milliseconds
The filesystem under path '/exercice/raw/clients.csv' is HEALTHY
```

### Interprétation

- **`replication=3`** — facteur configuré pour ce fichier.
- **`1 block(s)`** — le fichier (114 octets) tient dans un seul bloc HDFS (la taille de bloc par défaut est 128 Mo).
- **`blk_1073741825_1001`** — identifiant unique du bloc (`blk_<id>_<generation_stamp>`).
- **`Live_repl=3`** — 3 réplicas vivants, ce qui correspond bien au facteur demandé.
- **Trois DataNodes différents** hébergent physiquement le bloc :
  - `192.168.144.4:9866`
  - `192.168.144.2:9866`
  - `192.168.144.7:9866`
- **`HEALTHY`** — aucun bloc manquant, corrompu, ou sous-répliqué.

---

## 21.4.5 — Courte explication sur le rôle de la réplication

La **réplication** est le mécanisme central qui rend HDFS **tolérant aux pannes**. Chaque bloc d'un fichier est automatiquement copié sur **plusieurs DataNodes** (3 par défaut, selon `dfs.replication`). Cette redondance remplit quatre rôles essentiels :

1. **Tolérance aux pannes matérielles** — Si un DataNode tombe (perte de disque, coupure réseau, machine éteinte), les blocs qu'il hébergeait restent disponibles sur les autres DataNodes. Le NameNode détecte la disparition (absence de heartbeat pendant ~10 min 30 s) et déclenche automatiquement une **re-réplication** des blocs concernés vers d'autres DataNodes pour restaurer le facteur cible.

2. **Disponibilité continue (haute disponibilité des données)** — Les clients peuvent lire un fichier tant qu'**au moins une réplique** existe. Avec réplication = 3, le cluster tolère la perte simultanée de **2 DataNodes** sans aucune perte de données ni interruption de service.

3. **Localité de calcul (data locality)** — Lorsqu'un moteur comme Spark, MapReduce ou Hive planifie une tâche, le NameNode lui indique les DataNodes contenant les blocs nécessaires. La tâche peut ainsi s'exécuter **sur la même machine que les données**, ce qui élimine le trafic réseau et accélère drastiquement les traitements. Avoir 3 emplacements possibles par bloc augmente la probabilité qu'un exécuteur libre se trouve déjà sur l'un d'eux.

4. **Parallélisme en lecture** — Plusieurs clients peuvent lire le même bloc depuis des DataNodes différents en parallèle, ce qui répartit la charge et augmente le débit agrégé du cluster.

### Le compromis

La réplication a un **coût en stockage** : un fichier de 1 To avec `replication=3` consomme en réalité **3 To** sur le cluster. C'est ce que montre la colonne « taille stockée » de `du -h` (342 B = 114 × 3 pour notre fichier).

### Démonstration concrète vue dans cet atelier

Quand le facteur de réplication a été abaissé à 2 :
```
/exercice/raw/clients.csv  replication=2  Live_repl=2
  → 2 DataNodes : 192.168.144.4, 192.168.144.2
```

Puis remonté à 3 :
```
/exercice/raw/clients.csv  replication=3  Live_repl=3
  → 3 DataNodes : 192.168.144.4, 192.168.144.2, 192.168.144.7
```

Le NameNode a immédiatement choisi un **nouveau DataNode** (`.7`) pour accueillir la troisième copie. Cette adaptation dynamique est ce qui rend HDFS robuste : la **politique de placement par défaut** essaie de mettre les répliques sur des **racks différents** (pour survivre à la perte d'un rack complet) tout en équilibrant la charge entre DataNodes.

### En production

Le facteur de réplication n'est pas universellement 3 :

| Type de donnée                | Réplication recommandée   |
|-------------------------------|---------------------------|
| Données chaudes (working)     | 3 (standard)              |
| Petites données critiques     | 5 voire 7                 |
| Données froides / archives    | Erasure Coding (~1.5×)    |
| Données temporaires           | 1 ou 2                    |

Depuis Hadoop 3, **l'Erasure Coding** (codes Reed-Solomon) remplace souvent la réplication x3 pour les données froides : ~1,5× d'overhead au lieu de 3×, au prix d'une légère surcharge CPU à la lecture/écriture.

