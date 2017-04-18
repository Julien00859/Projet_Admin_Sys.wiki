Welcome to the Projet_Admin_Sys wiki!


## Routine de lancement des services

Sur chaque machine:

* Accéder à un vps depuis votre pc au moyen de votre identifiant et de votre clé d'accès: `pc$ ssh <user>@<vps> -i <path/to/rsa/key>`. Remplacer `<user>` par votre identifiant, `<vps>` par l'ip du vps, `<path/to/rsa/key>` par le chemin vers votre clé d'accès
* Une fois connecter, aller sur le compte du propriétaire du vps `sudo -iu <vps-owner>`. Remplacer `<vps-owner>` par le propriétaire du vps.
* Se déplacer sur le répertoire home de cet utilisateur: `cd ~`
* Arrêter (si nécessaire) tous les services de la machine courante: `docker-compose down`
* Relancer tous les services: `docker-compose start`

## Troubleshooting

* Ouvrir une _issue_ sur ce repo afin de détailler toute la démarche de résolution.
* Identifier le problème: service inaccessible, accès non-autorisé, service lent
*  