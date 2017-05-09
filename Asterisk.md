### Asterisk
#### Plan d'appel

| Services/Personne | Number | Conditions |
| ----------------- |:------:| ---------- |
| Directeur | 0100 | Peut joindre tout le monde en interne/externe, joignable que via la secrétaire |
| Secrétaire | 0105 | Tous les appels externes arrivent sur son poste, peut joindre n'importe qui |
| Ouvriers| 0110 | Poste fixe |
| Comptable | 0120 | Numéro commun, alterne entre les deux bureaux tant que pas de réponses |
| *Comptable_1* | 0121 | Unique pour le bureau 1, peut joindre exterieur + interieur sauf directeur |
| *Comptable_2* | 0122 | Unique pour le bureau 2, peut joindre exterieur + interieur sauf directeur |
| Commerciaux | 0130 | Unique pour le bureau, peut joindre exterieur + interieur sauf directeur |
| *Commerciaux en déplacement* | 0131 - 0149 | peut joindre exterieur + interieur sauf directeur |

;WOODYTOYS;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
[0100](mobile)
context=WT
fullname=Jean-Michel Directeur
username=jmDirecteur
secret=directeur

[0105](mobile)
context=WT
fullname=Nicole Secretaire
username=nSecretaire
secret=secretaire

[0110](posteFixe)
context=WT
fullname=poste Fixe Ouvriers
username=pfOuvriers
secret=pfouvriers

[0121](posteFixe)
context=WT
fullname=Compta_1
username=Compta_1
secret=compta1

[0122](posteFixe)
context=WT
fullname=Compta_2
username=Compta_2
secret=compta2

[0130](posteFixe)
context=WT
fullname=Compta_2
username=Compta_2


[0130](posteFixe)
context=WT
fullname=Compta_2
username=Compta_2
secret=commerciaux

[0131](mobile)
context=WT
fullname=CommDéplacement1
username=CommDéplacement1
secret=commMobile

[0132](mobile)
context=WT
fullname=CommDéplacement2
username=CommDéplacement2
secret=commMobile

[0133](mobile)
context=WT
fullname=CommDéplacement3
username=CommDéplacement3
secret=commMobile

[0134](mobile)
context=WT
fullname=CommDéplacement4
username=CommDéplacement4
secret=commMobile

[0135](mobile)
context=WT
fullname=CommDéplacement5
username=CommDéplacement5
secret=commMobile

