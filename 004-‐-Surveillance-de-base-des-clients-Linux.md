# Surveillance de base des clients Linux

## Introduction

Afin de pouvoir suivre la consommation CPU, RAM et disque de nos clients Linux, le modèle proposé par Prometheus implique le déploiement sur chaque hôte à surveiller d'un [node exporter](https://prometheus.io/docs/guides/node-exporter/) qui n'est rien d'autres qu'un conteneur disposant d'une api REST.

## CLIENT LINUX - Déploiement de l'agent

### Prérequis

Le 'Docker Engine' doit être déployé sur le client avant de pouvoir mettre en place de 'node exporter'.

### Node Exporter

#### Déployer le conteneur

``` 
docker run -d \
  --name node-exporter \
  --restart unless-stopped \
  --pid=host \
  -p 9100:9100 \
  -v /:/host:ro,rslave \
  prom/node-exporter:v1.9.1 \
  --path.rootfs=/host
```

#### Valider le bon fonctionnement

```
curl node-exporter:9100/metrics
```

```
//Résultat attendu
# TYPE process_virtual_memory_max_bytes gauge
process_virtual_memory_max_bytes 1.8446744073709552e+19
# HELP promhttp_metric_handler_errors_total Total number of internal errors encountered by the promhttp metric handler.
# TYPE promhttp_metric_handler_errors_total counter
promhttp_metric_handler_errors_total{cause="encoding"} 0
promhttp_metric_handler_errors_total{cause="gathering"} 0
# HELP promhttp_metric_handler_requests_in_flight Current number of scrapes being served.
# TYPE promhttp_metric_handler_requests_in_flight gauge
promhttp_metric_handler_requests_in_flight 1
# HELP promhttp_metric_handler_requests_total Total number of scrapes by HTTP status code.
# TYPE promhttp_metric_handler_requests_total counter
promhttp_metric_handler_requests_total{code="200"} 1
promhttp_metric_handler_requests_total{code="500"} 0
promhttp_metric_handler_requests_total{code="503"} 0
```

## PROMETHEUS - Configuration de l'agent et récupération des métriques

### Prérequis
Une fois le 'node exporter' fonctionnel et atteignable depuis le serveur prometheus, 

### Configuration

* Ajouter une cible (target) à la configuration 'prometheus.yml'.

```
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: 'node-exporter'

    static_configs:
      - targets:
          - <targetIp>:9100
```

#### Redémarrer prometheus

```
docker restart prometheus
```

```
//variante "à chaud"
curl -X POST <prometheus>/reload
```

* Vérifier l'intégration du nouveau client dans l'inventaire

```
http://<prometheus>/targets
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/5f5a075e-fb06-430d-80aa-73eaff1b6e73" width="600">
</p>

#### Tester les différentes requêtes (queries)

```
http://<prometheus>/graph
```

**CPU**

```
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

<img width="1180" height="801" alt="image"  />

<p align="center">
  <img src="https://github.com/user-attachments/assets/20d8bbc9-c489-4302-8941-d63c9272f144" width="600">
</p>


**RAM**

```
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/c8a577ab-e4ed-4816-9665-689b8c107518" width="600">
</p>

**DISQUE**

```
(1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/deeb9e33-74a9-4ed4-9c84-99d7d0039fa6" width="600">
</p>

## GRAFANA - Configuration du Dashboard

### Ajouter la source de données

```
GRAFANA -> Data sources -> Add new data source -> Select Prometheus
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/6c22df7a-e75e-44f5-8a32-22152cdda0e3" width="600">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fb18d4f0-5e40-40c2-a837-e23da44d9af4" width="600">
</p>

### Récupérer un modèle json de Dashboard

```
https://grafana.com/grafana/dashboards/1860-node-exporter-full/
```

### Importer un dashboard à l'aide d'un modèle json

```
GRAFANA -> DASHBOARD -> NEW -> IMPORT
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/f2724013-bc26-478b-9668-b08961bf551a" width="600">
</p>

### Résultat obtenu

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b33f1ce-87b7-4088-8fa6-493b67b5dfdb" width="600">
</p>

