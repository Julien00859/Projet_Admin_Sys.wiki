## __<p align="center">Projet Administration système et réseaux II<br> Rapport intermédiaire groupe 20</p>__

### Cahier des charges 
- Un site web statique pour pouvoir présenter leur entreprise et leurs produits aux clients potentiels dont l'adresse est [www.woodytoys.be](https://www.wt20.ephec-ti.be/index.html).

- Un site e-commerce dynamique B2B, dont l’adresse sera [b2b.woodytoys.be](https://b2b.wt20.ephec-ti.be/db), qui permettra aux revendeurs de passer leurs commandes. Le site devra faire la connection avec une base de données.

- L'entreprise veut bénéficier également d'un intranet qui n'est accessible que par les employés à l'adresse [intranet.woodytoys.be](https://intranet.wt20.ephec-ti.be). 

- Un accès internet pour tous les employés en plus de leur accès à l'intranet.

Concrètement, le client a besoin d'un serveur web qui se chargera de gérer les requêtes HTTP qu'il reçoit et d'afficher les pages web demandées correspondant aux trois adresses de l'entreprise. L'entreprise a également besoin d'un serveur DNS cache (un résolveur DNS) afin de pouvoir accéder à internet et un serveur DNS SOA, qui permettra au monde entier d'accéder aux deux sites publics de l'entreprise.


### Solutions techniques
<dl>
  <dt>Serveur web</dt>
  <dd>Les solutions sont multiples seulement les deux principaux serveurs web utilisés aujourd'hui sont Nginx et Apache. 

Nous avons décidé d'utiliser Nginx car ...</dd>

  <dt>Serveurs DNS</dt>
  <dd>De nombreuses solution softwares sont disponibles en matière de [software dns](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software)</dd>
</dl>
