# Choix du produit

## Prometheus et Grafana

La communauté autour de Sensu, qui a été le choix de départ, semble avoir progressivement suivi une tendance forte en se tournant vers Prometheus et Grafana, qui se distinguent par leur dynamisme et leur large adoption depuis plusieurs années.

Ces technologies, très orientées “cloud-native” (modèle pull plutôt que push, déploiement facilité via conteneurs, stockage de séries temporelles optimisé), en font aujourd’hui un choix particulièrement attractif.

Une première expérimentation réalisée il y a quelques années n’avait pas été concluante, notamment en raison des possibilités limitées d’action sur les nœuds surveillés. Cet aspect semble toutefois avoir significativement évolué depuis.

### Critères

#### Qualité de la documentation vs la communauté

Le portail officiel offre de nombreuses sources comme:

* [une discussion sur les futures évolutions](https://prometheus.io/community/),
* [un calendrier des événements publiques](https://prometheus.io/community/#calendar-for-public-events),
* [des descriptifs des dernières releases](https://prometheus.io/community/#developer-summits)
* [le code source](https://prometheus.io/community/#github)
* [les règles à suivre pour contribuer au projet](https://prometheus.io/community/#github)
* [lien avec la LFX Mentorship favorisant l'adoption des solutions open source](https://github.com/cncf/mentoring/tree/main/programs/lfx-mentorship)

Les observations sont toutes aussi positives pour Grafana:

* [La communauté](https://grafana.com/community/)
* [Tutoriels](https://www.youtube.com/playlist?list=PLDGkOdUX1Ujo27m6qiTPPCpFHVfyKq9jT)
* [Forum](https://community.grafana.com/?pg=community&plcmt=interact)
* [Un nombre impression de plugs-in](https://grafana.com/grafana/plugins/all-plugins/)

#### Mise à jour récente

La [dernière release date](https://github.com/prometheus/prometheus/releases/tag/v3.11.3) de quelques jours seulement.

#### Popularité du produit

Les statistiques sur Github parlent pour eux-mêmes.

* [Prometheus](https://github.com/prometheus/prometheus)
* [Grafana](https://github.com/grafana/grafana)

#### Ergonomie des interfaces graphiques

Prometheus dispose d'une interface d'administration sommaire pour la configuration via l'interface graphique que nous n'utiliserons guère.

Grafana quant-à-lui sera utilisé pour l'affichage. Il dispose de très nombreux Dashboard [pré-configurés](https://grafana.com/grafana/dashboards/) et tout en offrant la possibilité de construire sa [propre solution personnalisée](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/).

### Contraintes techniques

* Prometheus

|Critère|Source|Evaluation|
|:--|:--|:--|
|Self-hosting sur une distribution Linux|[Prometheus Installation](https://prometheus.io/docs/prometheus/latest/installation/#using-docker)<br>[Grafana Installation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/#install-grafana)|:+1:|
|Licence complète jusqu'à la fin du module|[Prometheus Licence](https://github.com/prometheus/prometheus/blob/main/LICENSE)<br>[Grafana Licence](https://grafana.com/licensing/)<br>[Prometheus Pricing](https://signoz.io/guides/is-prometheus-free-or-paid/#is-prometheus-free-or-paid)<br>[Grafana Pricing](https://grafana.com/pricing/)|:+1:|
|Dispose d'un agent pour Windows|[Prometheus - Windows Exporter](https://github.com/prometheus-community/windows_exporter)<br>[Grafana Windows Exporter Dashboard](https://grafana.com/grafana/dashboards/14694-windows-exporter-dashboard/)|:+1:|
|Dispose d'un agent pour Linux|[Prometheus Node Exporter](https://prometheus.io/docs/guides/node-exporter/)<br>[Grafana Linux System Overview](https://grafana.com/grafana/dashboards/2381-olympus/)|:+1:|

### Fonctionnalités

|Critère|Source|Evaluation|
|:--|:--|:--|
|Gestion d'accès au niveau d'un Dashboard|[Securing Prometheus](https://prometheus.io/docs/guides/basic-auth/)<br>[Sign in to Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana/)|:+1:|
|Surveillances des métriques de bases comme CPU, RAM, NETWORK|[Prometheus SNMP Exporter](https://github.com/prometheus/snmp_exporter)<br>[SNMP integration for Grafana](https://grafana.com/integrations/snmp/monitor/)|:+1:|
|Capacité d'agir sur des hôtes distants (gestion de services, récupération de log)|[Prometheus - Alert manager - non act](https://prometheus.io/docs/alerting/latest/alertmanager/)<br>[Grafana - no action](https://grafana.com/docs/grafana/latest/)|:-1:|
|Publier des messages sur des réseaux sociaux|[Prometheus - Alerting file layout](https://prometheus.io/docs/alerting/latest/configuration/#file-layout-and-global-settings)<br>[Grafana Notification](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/)|:+1:|
|Gestion de tickets (en s'appuyant sur un outil externe ni nécessaire)|[Prometheus - Alerting file layout](https://prometheus.io/docs/alerting/latest/configuration/#file-layout-and-global-settings)<br>[Grafana Notification](https://grafana.com/docs/grafana/latest/alerting/fundamentals/notifications/)|:+1:|
|Possibilité de surveillance d'environnement conteneurisé|[Docker and Prometheus](https://docs.docker.com/engine/daemon/prometheus/)<br>[Docker and Grafana](https://grafana.com/grafana/dashboards/15798-docker-monitoring/)|:+1:|

---

## Sensu - presque une bonne idée

Initialement la solution retenue était Sensu. Une toute récente release semblait annoncer plutôt une bonne nouvelle, mais en même temps une annonce de fin de maintenance a également été publiée.

* [Dépôt officiel Sensu](https://github.com/sensu/sensu-go) (avec une release très récente pourtant !!!!)
* [Annonce de fin du projet](https://discourse.sensu.io/t/sensu-go-is-unmaintained/3411)
