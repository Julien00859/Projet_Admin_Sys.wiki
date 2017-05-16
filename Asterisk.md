# Rapport mission 3 : Mise en place de la voix sur IP

### Cahier des charges

Notre entreprise WoodyToys désire être accessible à travers la VoIP depuis internet aussi bien sur softphone que sur poste de téléphonie IP. Plusieurs critères sont précisés quant à l'implémentation finale. 
* Tous les appels externes à l'entreprise doivent aboutir sur le poste de la secrétaire qui dispose d'un PC muni d'un softphone.
* Les communications entre les employés de l'entreprise doit être possible en interne, comme depuis l'extérieur. Seulement les appels vers le directeur doivent obligatoirement transiter par la secrétaire.
* Les ouvriers doivent disposer d'un poste fixe qui peut joindre les autres département internes à WoodyToys.
* Les deux bureaux du service comptable sont munis d'un poste fixe, il est possible d'appeler chaque poste par un numéro unique ou d'appeler les deux postes en alternance via un numéro unique.
* Les commerciaux ont un poste fixe dans leur bureau et leurs comptes doit fonctionner même en dehors du réseau de l'entreprise en cas de déplacement.
* Le directeur a un numéro qui peut joindre tout le monde.
* Tout le monde doit disposer d'une boite vocale.

### Besoin software/hardware

Il est nécessaire de disposer d'un serveur VoIP pour l'entreprise ainsi qu'un plan détaillé de numérotation de l'entreprise. Des logiciels softphones doivent être installés sur le PC de la secrétaire et les smartphones des commerciaux. Il faut acheter et configurer 4 postes de téléphone IP fixes.

**serveur VoIP**  
Nous avons décidé d'utiliser `Asterisk*`, solution libre et largement documentée. Ce qui nous permet de ne pas devoir acheter des solutions propriétaires comme celle proposée par Cisco, Wildix et autres ... Et de ne pas utiliser de logiciels comme Skype ou Discord possédant leurs propres serveurs fournisseurs de service, afin de pouvoir offrir une solution personnalisée mais moins chère à l'entreprise.
Nous avons utilisé une [image d'Asterisk](https://hub.docker.com/r/matiuso/debisterisk/) dont nous connaissions l'origine et que nous savions fiable comme base pour notre docker dédié à la VoIP.

Trois fichiers ont servi à la configuration d'asterisk: 
* `sip.conf` : contient les réglages généraux de sip et notamment les adresses IP à considérer comme locales et l'adresse extérieur à utiliser pour le NAT.
* `users.conf` : contient toutes les déclarations des identités SIP des employés de la société.
* `extensions.conf` : qui décrit ce qui arrive quand on tel ou tel numéro est appelé, en interne comme en externe.

**Softphones**  
Sur desktop nous utilisons X-Lite, particulièrement simple à utiliser et à configurer, gratuit et fonctionnant sur PC.
Sur smartphone, nous utilisons CSipSimple. Gratuit lui aussi, léger, il a le gros avantages de pouvoir configurer plusieurs comptes sur un même appareil (avantage conséquent pour la phase de développement et peut-être moins en production).

*Configuration X-Lite*  
[Configuration avec X-Lite](!https://github.com/NicoleEtLui/Projet_Admin_Sys_Martin/blob/master/settings_x_lite.PNG)
*Configuration CSipSimple*  
[Configuration avec CSipSimple](!https://github.com/NicoleEtLui/Projet_Admin_Sys_Martin/blob/master/CSipSimpleConf.png)

**Plan d'appel**  

| Services/Personne | Number | Conditions |
| ----------------- |:------:| ---------- |
|Extérieur|contact@wt20.ephec-ti.be| permet de contacter l'entreprise de l'extérieur|
| Directeur | 0100 | Peut joindre tout le monde en interne/externe, joignable que via la secrétaire |
| Secrétaire | 0105 | Tous les appels externes et les appels vers le directeur transitent par son poste, peut joindre n'importe qui |
| Ouvriers| 0110 | Poste fixe |
| Comptable | 0120 | Numéro commun, alterne entre les deux bureaux tant que pas de réponses |
| *Comptable_1* | 0121 | Unique pour le bureau 1, peut joindre exterieur + interieur sauf directeur |
| *Comptable_2* | 0122 | Unique pour le bureau 2, peut joindre exterieur + interieur sauf directeur |
| Commerciaux | 0130 | Unique pour le bureau, peut joindre exterieur + interieur sauf directeur |
| *Commerciaux en déplacement* | 0131 - 0149 | peut joindre exterieur + interieur sauf directeur |

Des ranges de numéro sont prévus en cas d'évolution de la société. Par exemple le 0 devant les numéros représente un site de WoodyToys, chaque site de WoodyToys pourra être identifié par un numéro. Autre exemple, si un nouveau bureau de comptable est créé, il reste des numéros dans le range 120-129, ce qui permet une continuité logique des numéros même si la société s'agrandit.

### Tests
* Un téléphone SIP externe à WoddyToys (qui n'est pas enregistrer sur le serveur SIP de WoodyToys) doit pouvoir joindre WoodyToys au travers de la secrétaire en appelant `contact@wt20.ephec-ti.be`.
* N'importe quel employé qui tente d'appeler le directeur tombe sur la secrétaire.
* un compte de commercial en dehors du réseau de l'entreprise peut appeler d'autres département.
* N'importe quel employé peut joindre n'importe quel autre employé (excepté le directeur).
* Quand on appelle le numéro unique du bureau des comptables, les deux téléphones doivent sonner en alternance jusqu'à ce que l'un décroche.
 
### Problèmes rencontrés 

* `wrong password - register forbidden` alors que tout fonctionnait, il y avait une faute typo dans `users.conf`, j'avais écrit [genera] au lieu de [general]
	
* Plus possibles d'enregistrer les contacts a partir de mon mobile android, il semblerait que c'est parce que j'avais commenter la ligne `canreinvite=yes;`.
  * même problème après avoir découvert que l'adrese considéré comme locale et l'adresse ip externe pour le nat était  à `79.137.38.238` alors que l'adresse ip externe doit être à `79.37.138.250`et locale doit être le réseau `172.16.0.0 /16`.

* 
```
[May 10 08:19:16] NOTICE[33][C-00000016]: chan_sip.c:26422 handle_request_invite: Call from '' (5.104.111.244:5074) to extension '00448546352022159' rejected because extension not found in context 'incoming'.

  == Using SIP RTP CoS mark 5

    -- Executing [1234@incoming:1] Goto("SIP/1001-00000007", "WT,0105,20") in new stack

    -- Goto (WT,0105,20)

    -- Auto fallthrough, channel 'SIP/1001-00000007' status is 'UNKNOWN'
```
Le problème était dans `extension.conf` , la priorité de l'extension était mise à 20 au lieu de 1

### Reste à implémenter

* La redirection d'appel à partir du poste de la secrétaire, vers le directeur notamment
* implémenter les voicemails grâce à `voicemail.conf`
* les appels de l'extérieur et vers l'extérieur

### sources
Livre en ligne Asterisk - http://asteriskdocs.org/en/3rd_Edition/asterisk-book-html-chunk/file_structure.html  
tuto - http://denisrosenkranz.com/tuto-installer-et-configurer-asterisk-sous-debian-6-et-ubuntu/  
tuto - http://www.supinfo.com/articles/single/531-installer-serveur-voip-asterisk-ses-clients  
tuto vidéo - https://www.youtube.com/watch?v=jMQfSsO1da4&list=PLnzEbgyK52Gu9fdVDHburrsG3KBIntXFK  
La bible voip - https://www.voip-info.org  
PDF en ligne asterisk - https://wiki.mdl29.net/lib/exe/fetch.php?media=braveo:asterisk_linksys_spa_de_a_a_z.pdf  
SIP Wikipedia - https://fr.wikipedia.org/wiki/Session_Initiation_Protocol  
SIP response - https://en.wikipedia.org/wiki/List_of_SIP_response_codes  
Exemple config SIP - http://www.pythagore-fd.fr/documents/extraits/pdf/formation-RS024-Asterisk-sip.conf.pdf   
What is a sip server - https://www.3cx.com/pbx/sip-server/  
http://areskibelaid.com/asterisk-on-docker/
http://asteriskdocs.org/en/2nd_Edition/asterisk-book-html-chunk/asterisk-APP-A-SECT-2.html