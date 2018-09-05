[Précédent](https://github.com/Bugnon/oc-2018/wiki/vitesse-max) | [Home](https://github.com/Bugnon/oc-2018/wiki) | [Suivant](https://github.com/Bugnon/oc-2018/wiki/changment-d'ordre)

# Ex 4.1 : Robot de compagnie
Modifiez le comportement du robot de compagnie pour qu’il bouge en avant quand le programme est exécuté et qu’il s’arrête lorsqu’il détecte le bord de la table (ou une bande de ruban adhésif noir).
## Thymio VPL
![Le programme VPL du robot de compagnie](https://github.com/Bugnon/oc-2018/blob/master/img/Prog-Robot-de-compagnie.png)

Le robot suit l'objet ou la main en fonction des capteurs à l'avant du Thymio. S'il détecte un bord de table, il s'arrête. Les leds du dessus indiquent son état. En rouge s'il est arrêté et en vert s'il fonctionne.
## Code
``
