## __<p align="center">Projet Administration système et réseaux II<br> Rapport intermédiaire groupe 20</p>__

### Repository
<https://github.com/Julien00859/Projet_Admin_Sys>

### Cahier des charges 
- Un site web statique pour pouvoir présenter leur entreprise et leurs produits aux clients potentiels dont l'adresse est [www.woodytoys.be](https://www.wt20.ephec-ti.be/index.html).

- Un site e-commerce dynamique B2B, dont l’adresse sera [b2b.woodytoys.be](https://b2b.wt20.ephec-ti.be/db), qui permettra aux revendeurs de passer leurs commandes. Le site devra faire la connexion avec une base de données.

- L'entreprise veut bénéficier également d'un intranet qui n'est accessible que par les employés à l'adresse [intranet.woodytoys.be](https://intranet.wt20.ephec-ti.be). 

- Un accès internet pour tous les employés en plus de leur accès à l'intranet.

Concrètement, le client a besoin d'un serveur web qui se chargera de gérer les requêtes HTTP(S) qu'il reçoit et d'afficher les pages web demandées correspondant aux trois adresses de l'entreprise. L'entreprise a également besoin d'un serveur DNS cache (un résolveur DNS) afin de pouvoir accéder à internet et un serveur DNS (SOA) qui permettra au monde entier d'accéder aux deux sites publics de l'entreprise. En fonction de la solution choisie, on implémentera un serveur dns supplémentaires pour l'intranet ou des listes d'accès spécifiques sur le nameserver de l'intranet.


### Solutions techniques
#### Serveur web

Nous sommes partis sur NGinx, un reverse proxy faisant également office de serveur HTTP(S) et de "load-balancer". Une [image officielle](https://hub.docker.com/_/nginx/) est disponible sur le `docker hub` en version alpine (très légère).
Afin de répondre au cahier des charges, nous avons mis en place plusieurs virtualhost: `www`, `b2b` et `intranet`.

* Les sites `www` et `intranet` sont directement gérés par [NGinx](https://github.com/Julien00859/Projet_Admin_Sys/wiki/NGINX) et présentent du contenu uniquement statique. Le site de l'intranet a la particularité d'être protégé par une liste d'accès.
* Le site `b2b` est relégué à [Flask](https://github.com/Julien00859/Projet_Admin_Sys/wiki/Flask) et possède une couche de persistance fournie par [PostgreSQL](https://github.com/Julien00859/Projet_Admin_Sys/wiki/PostgreSQL)

#### Serveur dns
De nombreuses solutions softwares sont disponibles en matière de [software dns](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software). 
Pour ne pas nous rajouter une difficulté en plus, nous travaillons avec Bind, nous avions pu le découvrir au premier quadrimestre et c'est également un des logiciels serveurs les plus utilisés dans le monde. Gratuit et fonctionnant sur Linux, il offre en plus, depuis la version Bind9, la gestion complète de DNSSEC et donc de la sécurité. 

Comme nous utilisons docker, nous avons utilisés une [image de Bind9](https://hub.docker.com/r/resystit/bind9/) trouvée sur docker hub qui a l'avantage d'être légère et entièrement fonctionnelle.

Pour la résolution DNS (accès à internet et accès de l'extérieur aux sites de l'entreprise), nous avons séparés physiquement le SOA du résolveur de manière à avoir moins de pertes de fonctionnalités en cas de crash d'un des deux serveurs. Idéalement il nous faudrait plus de redondances en déplaçant ces services sur un serveur de backup en plus de ceux déjà existants afin d'être vraiment résilient en cas de crash.

Pour l'intranet, nous avons décidé de dédié un serveur "hybride" à ce sujet. Concrètement il s'agit d'un serveur SOA configuré chez les hôtes comme second résolveur dns. Le glue record du SOA n'est pas transmis aux SOA du domaine supérieur de sorte qu'il soit invisible aux yeux du monde. Une tentative interne d'accès à l'intranet passera alors par le résolveur "hybride" (le premier n'apportant pas de réponses) qui renverra directement le RR du serveur web gérant l'intranet.


### Procédures de validations 
#### À partir d'un browser sur un pc externe à l'entreprise
* L'adresse <https://www.wt20.ephec-ti.be/index.html> renvoie la page HTML statique correspondante.
* L'adresse <https://b2b.wt20.ephec-ti.be/db> renvoie le résultat d'une adresse simple adressée à la database sous la forme d'un tableau associatif.
* L'adresse <https://b2b.wt20.ephec-ti.be/now> renvoie l'heure exacte et donc prouve que la page web répond toujours dynamiquement.
* L'adresse <https://intranet.wt20.ephec-ti.be> renvoie une erreur 403, l'accès est bien interdit de l'extérieur.
Cette dernière validation sera sans doute modifiée par la suite, pour l'instant l'erreur 403 est utilisée en terme de déboguage. En effet, l'erreur 403 prouve qu'il y a bien quelque chose derrière cette adresse, par la suite, l'erreur sera de type 404 Not found, ainsi, celui qui essayera d'y accéder n'aura aucune preuve que ce chemin existe ou pas.

* L'accès à toutes ces pages prouvent également que le SOA joue bien son rôle et est connu par le nameserver du domaine supérieur.

#### À partir d'un browser sur un pc interne à l'entreprise
* Les trois premières validations sont à appliquer telles quelle. Cependant si elles réussissent cela prouve ici que le serveur web joue bien son rôle mais également que le résolveur dns de l'entreprise fonctionne. 

* l'adresse <https://intranet.wt20.ephec-ti.be> renvoie à l'intranet et prouve que l'intranet est bien accessible de l'intérieur. De plus, il prouve également que le serveur dns responsable de l'intranet (le serveur "hybride") fonctionne. 

#### Remarques 
Dans notre projet, les seuls pc's de l'entreprise sont les serveurs OVH, donc les validations présentées dans le deuxième point doivent être réalisée en utilisant `dig`. 

### Solution déployée

#### Web

Le reverse proxy qui permet la gestion des différents sites web ainsi que les sites se trouvant sur le vps de julien. Le site `www` ainsi que le site `intranet` sont tous deux directement géré par NGinx. Tandis que le site dynamique `b2b` est géré par Flask avec une persistance des données via PostgreSQL.

Les fichiers de configuration de NGinx ainsi que les deux sites statiques se trouvent dans [`/nginx/`](https://github.com/Julien00859/Projet_Admin_Sys/tree/master/nginx/). Le site dynamique, le dockerfile associé et le script d'initialisation de la base de donné se trouvent dans [`/flask/`].(https://github.com/Julien00859/Projet_Admin_Sys/tree/master/flask/). Le docker-compose s'appelle `julien_docker-compose.yml` et se trouve à la racine.

##### Problèmes rencontrés : 

* L'image officielle de NGinx ne prévoit pas l'utilisation des dossiers `/etc/nginx/sites-available` et `/etc/nginx/sites-available`, toute la configuration se fait au travers du fichier `/etc/nginx/nginx.conf`.
* La directive `index` (bloc `server`) n'est pas encore prise en compte [#3](../issues/3).
* La directive `proxy_pass` (bloc `server`) retournait une erreur `502 - Bad Gateway` alors que le serveur web en aval tournait [#4](../issues/4).
* Le passage en HTTPS a rencontré de nombreux problèmes parmi lesquels:
    * Let's Encrypt n'arrivait pas à joindre le serveur pour générer les certificats.
    * La redirection de HTTP vers HTTPS se faisait sur un seul site.
    * Le passage d'une configuration standalone vers une configuration docker ne s'est pas fait en dix minutes [#8](../issues/8).
* La connexion depuis le serveur web ne fonctionnait pas [#5](../issues/5).
* Le script d'initialisation de la table `product` et l'insertion des données n'était pas chargée au lancement [#6](../issues/6).

#### DNS
Le SOA principal se trouve sur le vps de martin, il contient les RR et les CNAME nécessaires à l'accession des sites statiques et dynamique de l'entreprise. 

Le résolveur dns principal de l'entreprise se trouve sur le vps de julien. Accessible qu'en interne, il permet aux employés d'accéder à internet. 

Le résolveur "hybride" se trouve sur le vps de Pierre. Il contient les RR et CNAME nécessaires à l'accès à l'intranet. 

Tous les fichiers de configuration concernant le dns peuvent se trouver dans le [repository github](https://github.com/Julien00859/Projet_Admin_Sys/tree/master/dns) du projet.

Les fichiers qu'il a fallu modifié/configurés entièrement : 
* `bind/named.conf.local` : gestion des zones, et donc du domaine wt20.ephec-ti.be avec le lien vers le fichier de zone proprement dit db.wt20.ephec-ti.be.
* `bind/named.conf.options` : contient toutes les options nécessaires à la configuration du serveur dns et notamment l'autorisation de la récursion ou non et donc si le serveur est un SOA ou un résolveur dns.
* `bind/db.wt20.ephec-ti.be` : fichier de zone comportant tous les Resource Record de la zone.
* `docker-compose.yml` : fichier contenant la configuration permettant de lancer le service dns sur le serveur, mappant notamment les chemins locaux des fichiers aux chemins interne de l'image Bind9. On y trouve aussi le mappage des ports HOST:DOCKER précisant quels ports sont liés entre le serveur et le docker.
* `resolv.conf` : contenant une seule ligne, il définit le serveur comme nameserver pour le domaine.

##### Problèmes rencontrés : 
* Analyser la demande et imaginer les ressources nécessaires à mettre en place.
* Revenir sur Bind et ses fichiers de configurations, les TP du premier quadri sur le sujet n'avait pas été les plus faciles et il a fallu s'y replonger et revoir la théorie.
* Au niveau du docker-compose, lié les fichiers en local avec leurs chemins sur le docker respectifs. 
* Au niveau du fichier de zone, il y a eu un long blocage dû à l'oubli d'un point à la fin du chemin lié à `$ORIGIN`
* Le plus long blocage rencontré fut au moment du `docker-compose up`, le service ne voulait pas démarré car il n'arrivait pas à trouver le fichier de zone. Il a fallu longtemps avant de trouver le bon PATH dans le fichier `named.conf.local`.

##### Reste à implémenter : 
* gérer les accès aux différents sites, pour l'instant, tout le monde a accès à tout, qu'on soit dans l'entreprise ou en dehors. Avantage, l'extérieur sait accéder au site de l'entreprise, l'entreprise sait accéder à internet. 
* implémenter un serveur dns secondaire de secours, séparés physiquement du premier en cas de crash.
* implémenter la résolution inverse (facultatif).

### Schéma
#### Schéma physique

![physic](https://puu.sh/voz7I/2d4dced998.png)

#### Schéma logique
![logic](https://github.com/Julien00859/Projet_Admin_Sys/blob/master/AdminSYS.pdf)
