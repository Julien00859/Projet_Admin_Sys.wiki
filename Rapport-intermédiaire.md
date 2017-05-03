## __<p align="center">Projet Administration système et réseaux II<br> Rapport intermédiaire groupe 20</p>__

### Repositories
<https://github.com/Julien00859/Projet_Admin_Sys>  
<https://github.com/Julien00859/Projet_Admin_Sys_Julien>  
<https://github.com/NicoleEtLui/Projet_Admin_Sys_Martin>  
<https://github.com/reyt6/Projet_Admin_Sys_Pierre>

### Cahier des charges 
* Un site web statique pour pouvoir présenter leur entreprise et leurs produits aux clients potentiels dont l'adresse est [www.woodytoys.be](https://www.wt20.ephec-ti.be/index.html).
* Un site e-commerce dynamique B2B, dont l’adresse sera [b2b.woodytoys.be](https://b2b.wt20.ephec-ti.be/db), qui permettra aux revendeurs de passer leurs commandes. Le site devra faire la connexion avec une base de données.
* L'entreprise veut bénéficier également d'un intranet qui n'est accessible que par les employés à l'adresse [intranet.woodytoys.be](https://intranet.wt20.ephec-ti.be). 
* Un accès internet pour tous les employés en plus de leur accès à l'intranet.
* Chaque employé doit avoir sa propre adresse email
* L'employé peut utiliser n'importe quel client mail pour consulter ses messages et en envoyer.
* Deux adresses ([b2b@woodytoys.be](mailto:b2b@wt20.ephec-ti.be) et [contact@woodytoys.be](mailto:contact@wt20.ephec-ti.be)) sont redirigés vers la boite mail de la secrétaire.

Concrètement, le client a besoin d'un serveur web qui se chargera de gérer les requêtes HTTP(S) qu'il reçoit et d'afficher les pages web demandées correspondant aux trois adresses de l'entreprise. L'entreprise a également besoin d'un serveur DNS cache (un résolveur DNS) afin de pouvoir accéder à internet et un serveur DNS (SOA) qui permettra au monde entier d'accéder aux deux sites publics de l'entreprise. En fonction de la solution choisie, on implémentera un serveur dns supplémentaires pour l'intranet ou des listes d'accès spécifiques sur le nameserver de l'intranet. Concernant les emails, un serveur de mail doit gérer les protocoles SMTP et IMAP et permettre l'authentification sécurisé des employés via SSL.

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

#### Serveurs mail

La gestion des mails repose sur trois protocoles que sont SMTP (envoi), IMAP (consultation) et POP (récupération). En plus de nécessiter de ces trois protocoles, un service de mail efficace doit pouvoir filtrer les messages indésirable que sont les spams et les virus. Dans notre cas, les utilisateurs doivent pouvoir consulter leurs mails depuis plusieurs endroits, nous avons donc privilégié l’utilisation d’IMAP à POP. Afin que celui-ci puisse consulter ses messages également depuis un environnement publique non-sécurisé, la connexion au serveur de consultation doit pouvoir se faire de manière chiffrée.

### Procédures de validations 
#### À partir d'un browser sur un pc externe à l'entreprise
* L'adresse <https://www.wt20.ephec-ti.be/index.html> renvoie la page HTML statique correspondante.
* L'adresse <https://b2b.wt20.ephec-ti.be/db> renvoie le résultat d'une adresse simple adressée à la database sous la forme d'un tableau associatif.
* L'adresse <https://b2b.wt20.ephec-ti.be/now> renvoie l'heure exacte et donc prouve que la page web répond toujours dynamiquement.
* L'adresse <https://intranet.wt20.ephec-ti.be> est inconnu de l'extérieur. Si un pirate tente néanmoins d'y accéder en créant les requêtes de toute pièce, il recevra une erreur 403 - Accès non autorisé.
* L'adresse <https://intranet.wt20.ephec-ti.be> est accessible depuis l'intérieur.
* L'accès à toutes ces pages (depuis l'extérieur) prouvent également que le SOA joue bien son rôle et est connu par le nameserver du domaine supérieur.
* L'accès à l'intranet prouve que le SOA interne fait son boulot.
* Les emails envoyés depuis une des adresses d'employé arrivent directement dans la mailbox du destinataire (pas les spam)
* Les emails envoyés depuis l'extérieur à une des adresses d'employé sont accessibles par cet employés.
* L'employé peut configurer son client mail pour se connecter via SSL/TLS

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

#### Mail

Notre choix de logiciel s’est porté sur Postfix (SMTP), Dovecot (IMAP), ClamAV (anti-virus) et SpamAssassin (anti-spam).
Après la tentative infructueuse de contenairiser postfix et dovecot nous-même, nous avons décidé d’utiliser l’image docker-mailserver de Thomas VIAL, cette image propose out-of-the-box des scripts de configuration pour les 4 logiciels cités ci-dessus en plus d’autres outils de sécurité.

##### Problèmes rencontrés:
* Autant Postfix que Dovecot ont des documentations très obscures, il a été très compliqué de les faire fonctionner étant donné le retard que nous avions pris.
* La contenairisation a posé des problèmes aux niveaux des logs systèmes: basé sur une image debian minimale, la bibliothèque de log qu’utilise Dovecot n’était pas installée et n’a pas non plus été installée en même temps que Docevot (en temps que dépendance au paquet)
* Toujours pour la contenairisation, l’exécutable de postfix ne propose aucun mode de lancement en foreground, il a fallu développer sur place un script bash qui restait en foreground tant que postfix était actif (son pid dans /var/run)
* Notre client mail (thunderbird) ne validait pas nos certificats.

### Schéma
#### Schéma physique

![physic](../raw/master/physic_diagram.png)

#### Schéma logique
![logic](../raw/master/logic_diagram.png)
