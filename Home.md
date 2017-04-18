Welcome to the Projet_Admin_Sys wiki!


## Routine de lancement des services

Sur chaque machine:

* Se déplacer sur le compte de l'utilisateur associé au vps (user "julien" sur le vps de julien): 

    ssh <votre compte>
    sudo -iu <le compte associé>

* Arrêter (si nécessaire) tous les services de la machine courante: `docker-compose down`
* Relancer tous les services: `docker-compose start`

## Troubleshooting

* Ouvrir une _issue_ sur ce repo afin de détailler toute la démarche de résolution.
* Identifier le problème: service inaccessible, accès non-autorisé, service lent
*  