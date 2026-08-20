# YugabyteDB on Kubernetes

Cluster **YugabyteDB** haute disponibilité sur Kubernetes : déploiement Helm, placement multi-zone, chiffrement TLS, observabilité Prometheus/Grafana et tests de charge YSQL / YCQL.

Projet de platform engineering / SRE destiné à montrer un socle data distribué proche de la production, pas seulement un `helm install`.

## Objectif

Déployer une base **NewSQL** compatible PostgreSQL (YSQL) et Cassandra (YCQL), répliquée sur plusieurs nœuds et zones, avec :

- consensus et métadonnées gérés par 3 **yb-master**
- stockage et requêtes gérés par 3 **yb-tserver**
- trafic chiffré **node-to-node** et **client-to-server**
- métriques scrapées par Prometheus et visualisées dans Grafana
- validation sous charge via les sample apps officielles YugabyteDB

## Architecture

```mermaid
flowchart LR
  subgraph clients [Clients]
    AppYSQL[Apps YSQL :5433]
    AppYCQL[Apps YCQL :9042]
    LoadJob[Job load test]
  end

  subgraph k8s [Kubernetes]
    subgraph yb [YugabyteDB]
      M1[yb-master-0]
      M2[yb-master-1]
      M3[yb-master-2]
      T1[yb-tserver-0]
      T2[yb-tserver-1]
      T3[yb-tserver-2]
    end
    Prom[Prometheus]
    Graf[Grafana]
  end

  AppYSQL --> T1 & T2 & T3
  AppYCQL --> T1 & T2 & T3
  LoadJob --> T1 & T2 & T3
  M1 --- M2 --- M3
  T1 & T2 & T3 --> M1 & M2 & M3
  Prom -->|/prometheus-metrics| M1 & M2 & M3
  Prom --> T1 & T2 & T3
  Graf --> Prom
```

| Composant | Rôle |
| --- | --- |
| 3 × yb-master | Métadonnées, placement des tablets, consensus |
| 3 × yb-tserver | Données, YSQL, YCQL, YEDIS |
| TLS / PKI | Chiffrement interne et client, CA locale (`secure-data/ca.conf`) |
| Prometheus | Scraping masters, tservers, YSQL, YCQL, YEDIS |
| Grafana | Dashboard opérationnel (santé, ops/s, latences, RocksDB) |
| Job Kubernetes | Workloads `SqlInserts` et `CassandraKeyValue` en parallèle |

Placement :

- **node affinity** sur `topology.kubernetes.io/zone` ∈ `zone-a`, `zone-b`, `zone-c`
- **pod anti-affinity** sur `kubernetes.io/hostname` (un replica par nœud)
- anti-affinity de zone en `preferred` pour étaler les masters

Image utilisée : `yugabytedb/yugabyte:2025.1.0.1-b3`.

## Contenu du dépôt

| Fichier | Description |
| --- | --- |
| `values-yugabytes.yaml` | Values Helm du cluster (replicas, resources, TLS, affinity) |
| `yuga-allvalues.yaml` | Dump des values calculées (`helm get values --all`) pour référence |
| `values-prom.yaml` | Values Helm Prometheus + jobs de scrape YugabyteDB |
| `prom-cm.yaml` | ConfigMap Prometheus (cibles DNS internes du cluster) |
| `values-grafana.yaml` | Values Helm Grafana (LoadBalancer, persistence) |
| `yugabyte-dashbord.json` | Dashboard Grafana (masters, tservers, YSQL, YCQL, RocksDB) |
| `yugabyte-multi-loadtest.yaml` | Job de charge YSQL + YCQL |
| `secure-data/ca.conf` | Configuration OpenSSL de la CA (sans clé privée) |

Les clés privées, le certificat CA généré et `universe_key` sont volontairement exclus du dépôt (voir `.gitignore`).

## Prérequis

- Cluster Kubernetes avec au moins 3 nœuds, idéalement labellisés :

  ```text
  topology.kubernetes.io/zone=zone-a|zone-b|zone-c
  ```

- Helm 3
- StorageClass utilisable (exemple : `local-path` pour un lab)
- `openssl` si tu génères la CA toi-même
- Chart YugabyteDB : [https://charts.yugabyte.com](https://charts.yugabyte.com)

## Déploiement

### 1. Cluster YugabyteDB

```bash
helm repo add yugabytedb https://charts.yugabyte.com
helm repo update

helm install yb yugabytedb/yugabyte \
  -f values-yugabytes.yaml \
  --namespace default \
  --wait --timeout 15m
```

Avant d’activer TLS avec une CA fournie, injecte le certificat et la clé **en local** (ne les commite pas) :

```bash
# Exemple : coller le PEM encodé en base64 dans tls.rootCA.cert / tls.rootCA.key
# ou monter les fichiers via un Secret Kubernetes.
```

Sans CA injectée, tu peux t’appuyer sur Cert-Manager (`tls.certManager`) déjà préparé dans les values.

Vérification :

```bash
kubectl get sts,pods,svc -l app.kubernetes.io/name=yugabyte
kubectl exec -it yb-tserver-0 -- ysqlsh -h yb-tserver-0.yb-tservers -c 'SELECT version();'
```

### 2. Observabilité

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts

kubectl create namespace prometheus --dry-run=client -o yaml | kubectl apply -f -

helm install prometheus prometheus-community/prometheus \
  -n prometheus \
  -f values-prom.yaml

kubectl apply -f prom-cm.yaml

helm install grafana grafana/grafana \
  -f values-grafana.yaml
```

Dans Grafana :

1. Ajoute Prometheus comme datasource.
2. Importe `yugabyte-dashbord.json`.
3. Change le mot de passe admin dès le premier login (`values-grafana.yaml`).

Le dashboard couvre notamment : statut masters / tservers, ops/s et latences YSQL et YCQL (avg, p95, p99), consensus Raft, files RPC, RocksDB.

Adapte les FQDN de scrape si le namespace n’est pas `default` (`prom-cm.yaml`) ou `yb-demo` (`values-prom.yaml`).

### 3. Tests de charge

Le Job lance **deux conteneurs en parallèle** (`yb-sample-apps`) :

- **YSQL** — workload `SqlInserts` sur le port `5433`
- **YCQL** — workload `CassandraKeyValue` sur le port `9042`

Paramètres : 1 000 000 clés uniques, 800 000 writes, 200 000 reads, 8 threads lecture et 8 threads écriture.

```bash
kubectl apply -f yugabyte-multi-loadtest.yaml
kubectl logs -f job/yugabyte-loadtests -c ysql-inserts
kubectl logs -f job/yugabyte-loadtests -c ycql-keyvalue
```

Les identifiants du Job (`yugabyte` / `cassandra`) sont des **valeurs de démo**. Change-les avant tout usage hors lab.

## Générer une CA locale (optionnel)

```bash
openssl req -new -x509 -days 3650 \
  -config secure-data/ca.conf \
  -keyout secure-data/ca.key \
  -out secure-data/ca.crt
```

`ca.key` et `ca.crt` restent locaux grâce au `.gitignore`.

## Stack

Kubernetes · Helm · YugabyteDB · TLS / PKI · Prometheus · Grafana · Load testing (YSQL & YCQL)

## Avertissement

Ce dépôt est un **lab / portfolio**. Les mots de passe par défaut, LoadBalancers et ressources (500m–1 CPU, 512Mi–2Gi) ne conviennent pas à la production. Ne pousse jamais de clés, de `universe_key` ni de values Helm contenant une CA privée.
