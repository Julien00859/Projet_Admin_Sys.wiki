Flask est un micro-framework web pour python qui permet d'écrire des serveurs web dynamique en quelques lignes de code. Nous l'utilisons pour le site `b2b` qui a besoin d'une connexion à la base de donnée, cette connexion s'effectuant au travers de la bibliothèque psycopg2.

## Dépendances

* [Flask](https://pypi.python.org/pypi/Flask/0.12) micro-framework web
* [psycopg2](https://pypi.python.org/pypi/psycopg2) database-driver pour postgres

## Problèmes rencontrés

1) La connexion à la base de donnée ne s'effectuais pas [#5](../issues/5)

2) NGinx ne parvenait pas à reverse-proxy les requêtes vers Flask [#4](../issues/4)

## Sources

* [Flask sur PythonFullStack](https://www.fullstackpython.com/flask.html)
* [Flask mega-tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
* [Flask chez O'Reilly](http://shop.oreilly.com/product/0636920031116.do)
* [Flask doc](http://flask.pocoo.org/)
* [Psycopg2 doc](http://initd.org/psycopg/docs/index.html)