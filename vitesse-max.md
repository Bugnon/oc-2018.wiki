[Précédent](couleurs) | [Home](Home) | [Suivant](robot-de-compagnie)

# Ex 3.1 Vitesse Max

## Exercice 3.1
Modifiez la vitesse du bloc action moteurs de Thymio. À sa vitesse maximale, Thymio est-il toujours capable de s’arrêter avant le bord de la table ? Si non, à partir de quelle vitesse le robot ne peut plus s’arrêter ? Pouvez-vous empêcher le robot de tomber s’il va en arrière ?

## Thymio VPL

![Configuration](https://i.imgur.com/TPShBb5.png)

Lorsque le Thymio reçoit beaucoup d'infrarouges reflétés, activer les moteurs au max. Lorsque la réflection est faible, arrêt des moteurs.

## Code

```
# reset outputs
call sound.system(-1)
call leds.top(0,0,0)
call leds.bottom.left(0,0,0)
call leds.bottom.right(0,0,0)
call leds.circle(0,0,0,0,0,0,0,0)

onevent prox
	when prox.ground.delta[0] >= 450 and prox.ground.delta[1] >= 450 do
		motor.left.target = 500
		motor.right.target = 500
		emit pair_run 0
	end

	when prox.ground.delta[0] <= 400 and prox.ground.delta[1] <= 400 do
		motor.left.target = 0
		motor.right.target = 0
		emit pair_run 1
	end
```