### Configuration

Plusieurs fichiers ont servi à la configuration d'asterisk: 
* `sip.conf` : contient les réglages généraux de sip et notamment les adresses IP à considérer comme locales et l'adresse extérieur à utiliser pour le NAT.
* `users.conf` : contient toutes les déclarations des identités SIP des employés de la société.
* `extensions.conf` : qui décrit ce qui arrive quand on tel ou tel numéro est appelé, en interne comme en externe.
* `rtp.conf` : qui permet d'assigner les ports qui vont être ouverts pour la communication rtp.
* `logger.conf` : ou l'on définit le niveau de log que l'on souhaite et que l'on va surveiller.
* `voicemail.conf` : contient les règlages généraux pour toutes les boites vocales et les déclarations des boites vocales pour chaque employés de la société.

**Ajout d'un utilisateur interne** 
Exemple pour le poste fixe de la secrétaire : 
* Dans `users.conf`, venir ajouter un contexte pour cet utilisateur tel que : 
```
; ici on utilise le template (posteFixe), pour les utilisateurs mobiles, utiliser le template (mobile)
; la seule différence est que l'un a une adresse ip fixe et l'autre aps
[0105](posteFixe) ; 0105 est le nom d'utilisateur, préfixe d'appel
context=WT ; le contexte auquel il appartient
fullname=poste Fixe Secrétaire 
username=nSecrétaire ; le nom qui apparaitra a l'écran
secret=***** ; le password qui apparait en clair
```
* pour configurer sa boite mail, il faut configurer le fichier "voicemail.conf". Dans ce fichier, on déclare un contexte dans lequel toutes les boites vocales seront définies de la manière suivante:
```
;extension => mot de passe(numérique), nom de l'employé
0105=>****,secretaire
```
  Ensuite, on configure le fichier "users.conf" pour vérifier si le paramètre "hasvoicemail" est bien égal à "yes" dans le contexte "general".

  La dernière étape est d'aller dans le fichier "extension.conf" et y ajouter la fonction "VoiceMail(extension@contexte)" et "VoiceMailMain(extension@VoiceMail). Cette première fonction permet à asterisk de rediriger la personne qui appelle vers la boite vocale de l'extension appelée, si l'employé ne répond pas. La deuxième, permet aux employés d'avoir accès à leur boite vocale. 
```
;tous les numéros commencant par 01 sont redirigés vers le compte correspondant dans l'entreprise
exten=>_0XXX,1,Dial(SIP/${EXTEN},20)
exten=>_0XXX,2,VoiceMail(${EXTEN}@VoiceMail)
exten=>_0XXX,3,Hangup()
;redirection de l'extension vers sa boite vocale respective
exten=>_*123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)
exten=>_*123,2,Hangup()
```
**configuration du softphone**  

*Configuration X-Lite*  
![Configuration avec X-Lite](https://github.com/NicoleEtLui/Projet_Admin_Sys_Martin/blob/master/settings_x_lite.PNG)  

*Configuration CSipSimple*  
![Configuration avec CSipSimple](https://github.com/NicoleEtLui/Projet_Admin_Sys_Martin/blob/master/CSIPSImpleConf.png)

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
| VoiceMail | *123 |  |

Des ranges de numéro sont prévus en cas d'évolution de la société. Par exemple le 0 devant les numéros représente un site de WoodyToys, chaque site de WoodyToys pourra être identifié par un numéro. Autre exemple, si un nouveau bureau de comptable est créé, il reste des numéros dans le range 120-129, ce qui permet une continuité logique des numéros même si la société s'agrandit.
 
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
* L'enregistrement d'un message vocal d'ordinateur à gsm dure 5 secondes maximum et il est impossible d'écouter un message vocal sur gsm.
### Reste à implémenter

* La redirection d'appel à partir du poste de la secrétaire, vers le directeur notamment
* les appels de l'extérieur et vers l'extérieur.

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