[précédent](fin-de-ligne) | [Home](Home) | [suivant](discuter-des-effets)
# Exercice 5.3 
## Différents Parcours

### Le but de cette exercice est de comprendre de quel genre de code il est nécessaire afin de suivre différent **types** de parcours.

 #### _Un parcours avec des virages doux:_

##### Afin de suivre un chemin avec des virages doux il faut que quand le rebot détecte qu'il quitte le chemin il réagisse de manière **douce**. C'est-à-dire qu'il faut que le rebot tourne délicatement du sens opposé du détecteur qui ne détecte plus la ligne. 

 ```# variables for state
var state[4] = [0,0,0,0]
var new_state[4] = [0,0,0,0]

# reset outputs
call sound.system(-1)
call leds.top(0,0,0)
call leds.bottom.left(0,0,0)
call leds.bottom.right(0,0,0)
call leds.circle(0,0,0,0,0,0,0,0)

# subroutine to display the current state
sub display_state
	call leds.circle(0,state[1]*32,0,state[3]*32,0,state[2]*32,0,state[0]*32)

onevent prox
	when prox.ground.delta[0] >= 450 and prox.ground.delta[1] <= 400 do
		motor.left.target = 150
		motor.right.target = 0
		emit pair_run 0
	end

	when prox.ground.delta[0] <= 400 and prox.ground.delta[1] >= 450 do
		motor.left.target = 0
		motor.right.target = 150
		emit pair_run 1
	end

	when prox.ground.delta[0] <= 400 and prox.ground.delta[1] <= 400 do
		motor.left.target = 250
		motor.right.target = 250
		emit pair_run 2
	end

	when prox.ground.delta[0] >= 450 and prox.ground.delta[1] >= 450 do
		motor.left.target = 0
		motor.right.target = 0
		emit pair_run 3
	end```
