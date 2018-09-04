[Précédent - Changement d'ordre](changement-d-ordre) | [Home](Home) | [Suivant - Suivre une ligne](suivre-une-ligne)


# Ex 4.3 Capteurs horizontaux:
 

Les capteurs horizontaux avant sont numérotés 0, 1, 2, 3, 4 de gauche à droite. Les capteurs arrière sont numérotés 5 pour le gauche et 6 pour le droite. À la place d’utiliser les capteurs 0 et 4 comme jusqu’à maintenant :
* Utilisez le capteur 1 pour tourner le robot vers la gauche et le 3 pour tourner
vers la droite.
* Utilisez à la fois les capteurs 0 et 1 pour tourner le robot à gauche et à la fois les
capteurs 3 et 4 pour tourner le robot à droite.
* Ajouter une paire événement-actions pour les capteurs arrières 5 et 6.

## Thymio VPL:


## Code:

` # reset outputs
call sound.system(-1)
call leds.top(0,0,0)
call leds.bottom.left(0,0,0)
call leds.bottom.right(0,0,0)
call leds.circle(0,0,0,0,0,0,0,0)

onevent buttons
	when button.center == 1 do
		motor.left.target = 0
		motor.right.target = 0
		emit pair_run 5
	end


onevent prox
	when prox.horizontal[1] >= 2000 do
		motor.left.target = -200
		motor.right.target = 150
		emit pair_run 0
``
	end

	when prox.horizontal[3] >= 2000 do
		motor.left.target = 200
		motor.right.target = -200
		emit pair_run 1
	end

	when prox.horizontal[0] >= 2000 and prox.horizontal[1] >= 2000 do
		motor.left.target = -350
		motor.right.target = 350
		emit pair_run 2
	end

	when prox.horizontal[3] >= 2000 and prox.horizontal[4] >= 2000 do
		motor.left.target = 350
		motor.right.target = -400
		emit pair_run 3
	end

	when prox.horizontal[5] >= 2000 and prox.horizontal[6] >= 2000 do
		motor.left.target = 200
		motor.right.target = 200
		emit pair_run 4
	end
`