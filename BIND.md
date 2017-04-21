### Configuration :
Les différents fichier qui ont été configurés se trouvent [ici](https://github.com/Julien00859/Projet_Admin_Sys/tree/master/dns), sur le repository github dans l'onglet "dns".
Nous avons décidé d'utiliser une image légère de Bind9 tournant sur Alpine.

Les fichiers qu'il a fallu modifié/configurés entièrement : 
* `bind/named.conf.local` : gestion des zones, et donc du domaine wt20.ephec-ti.be avec le lien vers le fichier de zone proprement dit db.wt20.ephec-ti.be.
* `bind/named.conf.options` : contient toutes les options nécessaires à la configuration du serveur dns et notamment l'autorisation de la récursion ou non et donc si le serveur est un SOA ou un résolveur dns.
* `bind/db.wt20.ephec-ti.be` : fichier de zone comportant tous les Resource Record de la zone.
* `docker-compose.yml` : fichier contenant la configuration permettant de lancer le service dns sur le serveur, mappant notamment les chemins locaux des fichiers aux chemins interne de l'image Bind9. On y trouve aussi le mappage des ports HOST:DOCKER précisant quels ports sont liés entre le serveur et le docker.
* `resolv.conf` : contenant une seule ligne, il définit le serveur comme nameserver pour le domaine.

### Problèmes rencontrés : 
* Analyser la demande et imaginer les ressources nécessaires à mettre en place.
* Revenir sur Bind et ses fichiers de configurations, les TP du premier quadri sur le sujet n'avait pas été les plus faciles et il a fallu s'y replonger et revoir la théorie.
* Au niveau du docker-compose, lié les fichiers en local avec leurs chemins sur le docker respectifs. 
* Au niveau du fichier de zone, il y a eu un long blocage dû à l'oubli d'un point à la fin du chemin lié à `$ORIGIN`
* Le plus long blocage rencontré, au moment du `docker-compose up`, le service ne voulait pas démarré car il n'arrivait pas à trouver le fichier de zone. Il a fallu longtemps avant de trouver le bon PATH dans le fichier `named.conf.local`.
* l'ordre des déclarations des RR's dans le fichier de zone semble avoir de l'importance, je voulais séparer logiquement les différents RR's selon le service auxquels ils appartenaient. Cependant la zone `wt20.ephec-ti.be` n'a bien voulu se charger que quand j'ai déclaré le RR de type MX de la zone après le SOA et le NS.
### Reste à implémenter : 
* Séparer le SOA et le résolveur, au minimum logiquement, idéalement physiquement.
* gérer les accès aux différents sites, pour l'instant, tout le monde a accès à tout, qu'on soit dans l'entreprise ou en dehors. Avantage, l'extérieur sait accéder au site de l'entreprise, l'entreprise sait accéder à internet. Désavantage, sécurité, tout le monde sait accéder partout, notamment l'extérieur sait accéder à l'intranet censé être réservé aux employés de l'entreprise.
* implémenter un serveur dns secondaire de secours, séparés physiquement du premier en cas de crash.
* implémenté la résolution inverse (facultatif)


### Source :

https://openclassrooms.com/courses/apprenez-le-fonctionnement-des-reseaux-tcp-ip/le-service-dns

https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-private-network-dns-server-on-ubuntu-14-04

https://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-bind-zone.html

https://hub.docker.com/r/resystit/bind9/

https://www.linux.com/learn/docker-volumes-and-networks-compose

https://www.linux.com/learn/introduction-docker-compose-tool-multi-container-applications

http://wiki.goldzoneweb.info/configuration_et_optimisations_de_bind

https://kb.isc.org/article/AA-00503/0/Whats-the-difference-between-allow-query-cache-and-allow-recursion.html

http://h41361.www4.hpe.com/docs/base_doc/DOCUMENTATION/V50_HTML/SUPPDOCS/BIND_GDE/OPTIONS.HTM#Directory