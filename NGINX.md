NGinx est à la fois un reverse-proxy, un serveur de cache et un serveur web. Nous l'utilisons comme point d'entré de toute l'architecture web.

## Problèmes rencontrés

1) L'image officiel de nginx ne prévoit pas l'utilisation des dossiers `/etc/nginx/sites-available` et `/etc/nginx/sites-available`. Au lieu de ceci, la config se fait au travers du dossier `/etc/nginx/nginx.conf`

2) La directive `index` (bloc `server`) n'est pas encore prise en compte [#3](../issues/3)

3) La directive `proxy_pass` (bloc `server`) retournais une erreur `502 - Bad Gateway` alors que le serveur web en aval tournait [#4](../issues/4)

4) Le passage en HTTPS a rencontré de nombreux problèmes parmi lesquels:

    1) Let's Encrypt n'arrivait pas à joindre le serveur pour générer les certificats

    2) La redirection de HTTP vers HTTPS se faisait sur un seul site

    3) Le passage d'une configuration standalone vers une configuration docker ne s'est pas fait en dix minutes

## Sources

* [NGinx](https://nginx.com)
* [Let's Encrypt](https://letsencrypt.org/)
* [Image Docker](https://hub.docker.com/_/nginx/)