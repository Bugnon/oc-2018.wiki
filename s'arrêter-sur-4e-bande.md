[Précédent](https://github.com/Bugnon/oc-2018/wiki/compter-de-15-a-0)|[Home](https://github.com/Bugnon/oc-2018/wiki)|[Suivant](https://github.com/Bugnon/oc-2018/wiki/angles)

# Ex 5.4 : S'arrêter sur **4e** bande
## But de l'exercice :
Coller des petites bandes de ruban adhésif noir (ou dessinez simplement) à intervalles réguliers sur une surface blanche. Écrivez ensuite un programme qui fait que Thymio avance et s’arrête lorsqu’il passe sur la quatrième bande.

## VPL :
Il faut incrémenter une variable à chaque passage sur une ligne. Par exemple, lors du passage de la troisième ligne, il faut l'action suivante :

![IMG](https://github.com/Bugnon/oc-2018/blob/master/img/9.5_img.PNG)

Pour passer le nombre de 2 à 3 lors du passage sur la ligne.

# Code :
```
# variables for state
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

onevent buttons
	if button.forward == 1 then
		new_state[0] = 0
		new_state[1] = 0
		new_state[2] = 0
		new_state[3] = 0
		motor.left.target = 200
		motor.right.target = 200
	end
	if button.center == 1 then
		motor.left.target = 0
		motor.right.target = 0
	end

	call math.copy(state, new_state)
	callsub display_state

onevent prox
	if prox.ground.delta[0] &lt; 350 and prox.ground.delta[1] &lt; 350 and state[0] == 0 and state[1] == 0 and state[2] == 0 and state[3] == 0 then
		new_state[0] = 0
		new_state[1] = 1
		new_state[2] = 0
		new_state[3] = 0
	end
	if prox.ground.delta[0] &lt; 350 and prox.ground.delta[1] &lt; 350 and state[0] == 0 and state[1] == 1 and state[2] == 0 and state[3] == 0 then
		new_state[0] = 1
		new_state[1] = 0
		new_state[2] = 0
		new_state[3] = 0
	end
	if prox.ground.delta[0] &lt; 350 and prox.ground.delta[1] &lt; 350 and state[0] == 1 and state[1] == 0 and state[2] == 0 and state[3] == 0 then
		new_state[0] = 1
		new_state[1] = 1
		new_state[2] = 0
		new_state[3] = 0
	end
	if prox.ground.delta[0] &lt; 350 and prox.ground.delta[1] &lt; 350 and state[0] == 1 and state[1] == 1 and state[2] == 0 and state[3] == 0 then
		new_state[0] = 0
		new_state[1] = 0
		new_state[2] = 1
		new_state[3] = 0
		motor.left.target = 0
		motor.right.target = 0
	end
```
