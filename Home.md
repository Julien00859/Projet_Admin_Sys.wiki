Welcome to the Projet_Admin_Sys wiki!


## Routine de lancement des services

Sur chaque machine:

* Accéder à un vps depuis votre pc au moyen de votre identifiant et de votre clé d'accès.
* Une fois connecter, aller sur le compte du propriétaire du vps.
* Se déplacer sur le répertoire home de cet utilisateur, ensuite dans le dossier `Projet_Sys_Admin` ensuite dans le dossier au même nom que l'utilisateur.
* Arrêter (si nécessaire) tous les services de la machine courante
* Relancer tous les services

Commandes: 

    pc$ ssh <user>@<vps-ip> -i <path/to/rsa/key>
    vps$ sudo -iu <vps-owner>
    vps$ cd ~/Projet_Admin_Sys_<vps-owner>/
    vps$ docker-compose stop
    vps$ docker-compose start

## Gestion des comptes mail

* Accéder à un vps depuis votre pc au moyen de votre identifiant et de votre clé d'accès.
* Une fois connecter, aller sur le compte du propriétaire du vps.
* Se déplacer sur le répertoire home de cet utilisateur, ensuite dans le dossier `Projet_Admin_Sys_Pierre`
* Un exécutable nommé `setup.sh` permet d'ajouter, de retirer et de modifier des utilisateurs

Commandes: 

    pc$ ssh <user>@<vps-pierre> -i <path/to/rsa/key>
    vps$ sudo -iu pierre
    vps$ cd ~/Projet_Admin_Sys_Pierre/
    vps$ ./setup.sh

## Configuration du client mail

Configuration de Thunderbird

![thunderbird](https://cdn.discordapp.com/attachments/319872590128742400/320123420656271362/config_thunderbird.png)

## Troubleshooting

* Ouvrir une _issue_ sur ce repo afin de détailler toute la démarche de résolution.
* Identifier le problème: service inaccessible, accès non-autorisé, service lent, ...
* Une fois le problème identifier, suivre la démarche pour ce problème spécifique
