[Précédent](https://github.com/Bugnon/oc-2018/wiki/suivre-une-ligne)|[Home](https://github.com/Bugnon/oc-2018/wiki)|[Suivant](https://github.com/Bugnon/oc-2018/wiki/différents-parcours)

# Ex 5.2 Fin de ligne
## Donnée
Modifiez le programme de l’exercice précédent pour que le robot tourne à droite quand il arrive au bout de la ligne. Que se passe-t-il ?
Il serait bien de pouvoir se rappeller quel capteur était le dernier à perdre le contact avec la ligne afin de faire tourner le robot dans la bonne direction pour retrouver la ligne. Dans le Chapitre 8, nous apprendrons à Thymio à se rappeler ces informations.

## Programme
![Ex 5.2 programme](https://github.com/Bugnon/oc-2018/blob/master/img/Exercice%205.2.png)

##Code

``# reset outputs
call sound.system(-1)
call leds.top(0,0,0)
call leds.bottom.left(0,0,0)
call leds.bottom.right(0,0,0)
call leds.circle(0,0,0,0,0,0,0,0)

onevent prox
	when prox.ground.delta[0] <= 400 and prox.ground.delta[1] <= 400 do
		motor.left.target = 150
		motor.right.target = 150
		emit pair_run 0
	end

	when prox.ground.delta[0] >= 450 and prox.ground.delta[1] <= 400 do
		motor.left.target = 100
		motor.right.target = -100
		emit pair_run 1
	end

	when prox.ground.delta[0] <= 400 and prox.ground.delta[1] >= 450 do
		motor.left.target = -100
		motor.right.target = 100
		emit pair_run 2
	end

	when prox.ground.delta[0] >= 450 and prox.ground.delta[1] >= 450 do
		motor.left.target = 300
		motor.right.target = -300
		emit pair_run 3
	end``