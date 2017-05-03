Postfix est un serveur SMTP, il permet l'envoi et la redirection des emails. Il sert aux utilisateurs interne pour envoyer des emails sur internet et aux utilisateurs hors du réseau d'envoyer leurs mails aux utilisateurs interne.

Dovecot est un serveur IMAP/POP3 pour linux, il permet de télécharger/visionner des emails pour un compte utilisateur donné. Nous l'utilisons en parallèle à Postfix dans le cadre de la gestion des emails des utilisateurs.

## Problèmes rencontrés

De nombreux problèmes quant à la configuration de la paire Postfix/Dovecot ont été rencontré:

1) Le sérieux manque de tutoriel précis et exhaustif en ligne.
2) La documentation officiel très peut compréhensible et qui a très mal vieilli.
3) Sur dovecot, le trop grand nombre de fichier à configurer.
4) Sur postfix, la configuration totalement obscure sans aucun commentaire.
5) Concernant la containerisation:
	1) La bibliothèque de log qu'utilise Dovecot n'est pas installé de base sur un debian-jessie minimal et n'est pas non plus installé en temps que dépendance de Dovecot.
	2) L'exécutable de postfix ne propose pas de se lancer en foreground, il a fallu développer un script bash qui reste en foreground tant que le pid de postfix existe.

## Sources

* [Image Dovecot](https://github.com/tomav/docker-mailserver)
* [Documentation officielle de Postfix](http://www.postfix.org/documentation.html)
* [Documentation officielle de Dovecot](https://wiki2.dovecot.org/FrontPage?action=show&redirect=PageD%27Accueil)
* [Tutoriel sur DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-configure-a-mail-server-using-postfix-dovecot-mysql-and-spamassassin)
