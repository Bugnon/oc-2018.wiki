[Précédent](https://github.com/Bugnon/oc-2018/wiki/Determine) | [Home](https://github.com/Bugnon/oc-2018/wiki) | [Suivant](https://github.com/Bugnon/oc-2018/wiki/Attire-et-repousse)
# Insistant
## Propriétés
Le robot avance jusqu’à ce qu’il détecte un objet. Il recule alors
pendant une seconde et ensuite avance de nouveau.
## Programme
![](http://puu.sh/BsQ1E/85b2814c6c.png)
## Explication
Le robot va _avancer_ quand on va l'enclencher puis dès qu'il sera _près d'un objet_, un _timer_ d'_une seconde_ est lancé pendant le quel le robot **recule**. Quand le _timer_ est _fini_, le robot se remet à **avancer**.
## Code
```
# variables for state
var state[4] = [0,0,0,0]
var new_state[4] = [0,0,0,0]

# stop timer 0
timer.period[0] = 0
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
	when button.forward == 1 do
		motor.left.target = 350
		motor.right.target = 350
		new_state[2] = 1
		emit pair_run 0
	end

	call math.copy(state, new_state)
	callsub display_state


onevent prox
	when prox.horizontal[0] >= 1100 and prox.horizontal[1] >= 1100 and prox.horizontal[2] >= 1100 and prox.horizontal[3] >= 1100 and prox.horizontal[4] >= 1100 do
		if state[2] == 1 then
			new_state[1] = 1
			new_state[2] = 0
			timer.period[0] = 1000
			motor.left.target = -350
			motor.right.target = -350
			emit pair_run 1
		end
	end

	call math.copy(state, new_state)
	callsub display_state


onevent timer0
	timer.period[0] = 0
	if state[1] == 1 then
		motor.left.target = 500
		motor.right.target = 500
		new_state[1] = 0
		new_state[2] = 1
		emit pair_run 2
	end

	call math.copy(state, new_state)
	callsub display_state
```
