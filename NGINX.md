NGinx est à la fois un reverse-proxy, un serveur de cache et un serveur web. Nous l'utilisons comme point d'entré de toute l'architecture web.

## Problèmes rencontrés

1) L'image officiel de nginx ne prévoit pas l'utilisation des dossiers `/etc/nginx/sites-available` et `/etc/nginx/sites-available`, toute la configuration se fait au travers du fichier `/etc/nginx/nginx.conf`

2) La directive `index` (bloc `server`) n'est pas encore prise en compte [#3](../issues/3)

3) La directive `proxy_pass` (bloc `server`) retournais une erreur `502 - Bad Gateway` alors que le serveur web en aval tournait [#4](../issues/4)