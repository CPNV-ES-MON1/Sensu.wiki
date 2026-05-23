# Configuration matérielle du serveur

Voici les besoins en ressources nécessaires pour déployer Prometheus et Grafana sur un environnement Docker.

Note : [différentes variantes de déploiements](https://prometheus.io/docs/prometheus/latest/installation/)

Pour ce projet, la partie IaaS est déjà livrée à l'aide d'un projet Terraform. Il sera mis à l'étude les outils de déploiement dans un second temps. Soit un déploiement complémentaire avec Terraform pour personnaliser les instances, soit un autre outil de déploiement.

[Une issue a été ouverte à cette fin](https://github.com/CPNV-ES-MON1/prometheus-grafana/issues/21.).

## Dépendances

### Système d'exploitation

Docker propose différentes distributions sans en conseiller une en particulier. La version [Debian 13](https://docs.docker.com/engine/install/debian/#prerequisites) est retenue afin d'être sur une distribution déjà bien maîtrisée par notre équipe et très répandue. De plus notre environnement de développement est aligné sur cet OS.

Concernant les conteneurs Prometheus et Grafana, aucunes spécifications sur la version du Docker Engine. Nous partons donc sur la LTS actuelle et n'allons pas fixer une version spécifique. Au moment de notre projet nous en sommmes à la version `Docker version 29.5.2`.

### Ressources matérielles requises

 Hôte Docker

|Composant|OS|Docker Engine|Prometheus|Grafana|Approche/Commentaire|Décision
|:--|:--|:--|:--|:--|:--|
|Version|[Debian 13](https://www.debian.org/download)<br>[Debian Minimum Requirements](https://www.debian.org/releases//bookworm/i386/ch03s04.en.html)|[Docker v29](https://docs.docker.com/engine/install/debian/#prerequisites)|[Prometheus image:latest](https://hub.docker.com/r/prom/prometheus)|[Grafana image:latest](https://hub.docker.com/r/grafana/grafana)|Nous obtons pour fixer la version de l'OS ainsi que le Docker Engine. Par contre les conteneurs seront mis à jour à chaque déploiement (latest).|
|vCPU|1|2 Recommended||||
|vRAM|512Mb|4Go|<512Mo|||
|System Storage (SSD)|4Go||
|Swap|0Go|A corriger pour suivre ces [recommandations](https://wiki.debian.org/Swap)[issue](https://github.com/CPNV-ES-MON1/prometheus-grafana/issues/20)||||

* [Debian - Meeting minimum hardware requirements](https://www.debian.org/releases//bookworm/i386/ch03s04.en.html)
* [Docker - System prerequisites](https://docs.docker.com/engine/install/debian/#prerequisites)

##### Choix
Le système d'exploitation, étant donné le choix de Docker, est vaste. 

*Prometheus*

|Composant|Valeur|Commentaire|
|:--|:--|:--|
|vCPU|1-2|en concurrence avec l'OS|
|vRAM|4 Go|en concurrence avec l'OS|
|OS Storage|8Go - SSD|en concurrence avec l'OS pour le binaire du Docker uniquement|
|Docker External Data Storage|15 Go - SSD|Dédiée pour Docker|

*Grafana*

|Composant|Valeur|
|:--|:--|
|vCPU|1-2|
|vRAM|2 Go (en sus des besoins de l'OS|
|OS Storage|voir la taille de l'image|
|Grafana External Data Storage|10 Go - SSD|

Network : Ensure low-latency network connectivity between Prometheus and monitored services.


## Sources

Prometheus reste très vague concernant les pré-requis. Cela est certainement dû au contexte d'utilisation qui peut faire varier les demandes en ressources. Nous avons trouvé de la documentation chez Grafana tout comme sur le site spécialisé "Massed Compute". Ces deux sources nous ont aidé à définir les pré-requis.

* [Grafana Source](https://grafana.com/docs/enterprise-traces/latest/setup/hardware-requirements/)
* [Massed Compute - System Requirements](https://massedcompute.com/faq-answers/?question=What%20are%20the%20system%20requirements%20for%20running%20Prometheus%20and%20Grafana%20in%20a%20Kubernetes%20cluster?)