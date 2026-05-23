# Configuration matérielle du serveur

Voici les besoins en ressources nécessaires pour déployer Prometheus et Grafana sur un environnement Docker.

Note : selon la documentation officielle, une variante avec K8s est proposée. Nous verrons si en fin de projet nous intégrons l'orchestrator. Pour l'instant seul le Docker Engine sera exploité.

## Dépendances

* Système d'exploitation

Docker propose différentes distributions sans en conseiller une en particulier. La version [Debian 13](https://docs.docker.com/engine/install/debian/#prerequisites) est retenue afin d'être sur une distribution déjà bien maîtrisée par notre équipe et très répandue. De plus notre environnement de développement est aligné sur cet OS.

Concernant les conteneurs Prometheus et Grafana, aucunes spécifications sur la version du Docker Engine. Nous partons donc sur la LTS actuelle et n'allons pas fixer une version spécifique. Au moment de notre projet nous en sommmes à la version `Docker version 29.5.2`.

* Ressources matérielles requises

* Hôte Docker

|Composant|Valeur|Commentaire|
|:--|:--|
|OS|Debian 13|-|
|vCPU|2||
|vRAM|4Go|300 Mo consommé par l'OS avant installation|
|Swap|0Go|A corriger pour suivre ces [recommandations](https://wiki.debian.org/Swap)[issue](https://github.com/CPNV-ES-MON1/prometheus-grafana/issues/20)|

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

* [Hardware Requirements for prod](https://grafana.com/docs/enterprise-traces/latest/setup/hardware-requirements/)
* [Grafana](https://grafana.com/docs/enterprise-traces/latest/setup/hardware-requirements/)
* [Massed Compute - System Requirements](https://massedcompute.com/faq-answers/?question=What%20are%20the%20system%20requirements%20for%20running%20Prometheus%20and%20Grafana%20in%20a%20Kubernetes%20cluster?)