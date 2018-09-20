[précédent](avancer-jusque-au-mur) | [Home](Home) | [suivant](vitesse-max)
# Ex 2.1 Couleurs
##  Le but de cet exercice est de changer les couleurs de notre Thymio avec le programme VPL.

Pour commencer, vous devez  tout d'abord brancher votre Thymio sur votre ordinateur et ouvrir VPL. 
Vous décidez de changer la couleur de votre robot en rouge lorsque vous appuyez sur son _bouton central_.
Pour ceci, nous allons glisser sur la colonne d'evènements l'image où les quatre boutons principaux du Thymio sont affichés. 
![VPL image 1](https://github.com/Bugnon/oc-2018/blob/master/img/Capture%20d’écran%202018-09-04%20à%2009.10.17.png?raw=true)

Ensuite, nous allons glisser sur la colonne des actions l'image où les trois couleurs principales du Thymio sont affichées. 

![VPL image 2](https://github.com/Bugnon/oc-2018/blob/master/img/Capture%20d’écran%202018-09-04%20à%2009.10.35.png?raw=true)

Apres, il faudra appuyer sur le bouton central pour qu'il soit activé et qu'i devienne rouge.
 
![VPL image 3](https://github.com/Bugnon/oc-2018/blob/master/img/Capture%20d’écran%202018-09-04%20à%2009.07.11.png?raw=true)

Pour que la partie supérieure du Thymio devienne rouge, il faut appuyer sur le logo "play" clignotant entre bleu et vert 
![VPL image 4](https://github.com/Bugnon/oc-2018/blob/master/img/Capture%20d’écran%202018-09-04%20à%2009.27.46.png?raw=true)![VPL image 5](https://github.com/Bugnon/oc-2018/blob/master/img/Capture%20d’écran%202018-09-04%20à%2009.16.27.png?raw=true)
 situé en haut de la page VPL. 

Maintenant, vous pouvez appuyer sur le bouton central de votre Thymio et il deviendra rouge. 

```Code:
# reset outputs
call sound.system(-1)
call leds.top(0,0,0)
call leds.bottom.left(0,0,0)
call leds.bottom.right(0,0,0)
call leds.circle(0,0,0,0,0,0,0,0)

onevent buttons
	when button.center == 1 do
		call leds.top(32,0,0)
		emit pair_run 0
	end
```
 
