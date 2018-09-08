[Précédent](couleurs) | [Home](Home) | [Suivant](robot-de-compagnie)

# Exercice 3.1 : Vitesse Max

## Donnée

Modifiez la **vitesse** du _bloc action moteurs_ de Thymio. À sa **vitesse maximale**, Thymio est-il toujours _capable de s’arrêter avant le bord de la table_? Si non, à partir de quelle vitesse le robot ne peut plus s’arrêter? Pouvez-vous empêcher le robot de tomber s’il va en arrière?

## Réponses

À sa **vitesse maximale**, _Thymio risque de chuter de la table_. Le fait de _baisser la vitesse_ comme sur l'image suivante permet de d'éviter ce problème. 

![Vitesse à target=300](https://github.com/Bugnon/oc-2018/blob/5544767a897fc4088aa9f39ee9c9c734a400540f/img/3.1%20Vitesse%20Max%202.png?raw=true)

Il est impossible d'empêcher le Thymio de tomber de la table **en marche arrière**, celui-ci _n'ayant pas de capteurs infrarouges à l'arrière_. 
## Thymio VPL

![Configuration](https://github.com/Bugnon/oc-2018/blob/5544767a897fc4088aa9f39ee9c9c734a400540f/img/3.1%20Vitesse%20Max%201.png?raw=true)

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