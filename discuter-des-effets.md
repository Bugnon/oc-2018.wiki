[Précédent](https://github.com/Bugnon/oc-2018/wiki/differents-parcours)|[Home](https://github.com/Bugnon/oc-2018/wiki)|[Suivant](https://github.com/Bugnon/oc-2018/wiki/code-Morse)

# Ex 5.4
## But de l'exercice

Discutez les effets que les modifications suivantes au Thymio auraient sur les
capacités du robot à suivre une ligne :

— L’événement de lecture des capteurs de sol devient plus ou moins **fréquent**.

— Les capteurs sont **plus** éloignés ou proche l’un de l’autre.

— Il y a **plus** que deux capteurs de sol sous le robot.


### L’événement de lecture des capteurs de sol devient plus ou moins **fréquent**
Il est utile de bien régler la fréquence de lecture des capteurs car si le robot n’effectue pas de lecture assez fréquemment il pourrait ne pas s’appercevoir qu’il a quitté la line. Tandis que si il en fait trop régulièrement cela pourrrait surcharger le robot d’information et qu’il n’arrive pas à analyser toutes les données et donc pourrait ne plus réussir à suivre  la ligne.

### Les capteurs sont **plus** éloignés ou proche l’un de l’autre.

Il est important de réfléchir au positionnement des capteurs de sol car si il y a trop d’espace entre eux le robot n’arriverait pas à suivre la ligne à moins qu’elle soit assez large. Par contre si les capteurs sont trop proche l’un de l’autre, le problème serait que les deux capteurs pourraient ne plus voir la ligne en même temps. Le robot serait donc perdu

### Il y a **plus** que deux capteurs de sol sous le robot.

Le robot Thymio contient deux capteurs de sols à l’avant. Cela permet déjà de savoir de quel côté se déroule une action mais si il en avait plus, il serait capable de mieux comprendre l’environnement qui l’entoure et serait capable de mieux réagir à certaine situation comme lorsqu’il doit suivre une ligne. Cela permettrait au programmeur de créer un programme qui réagirait mieux aux différents obstacles. 