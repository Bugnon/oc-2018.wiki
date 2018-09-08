[Précédent](Timide) | [Home](Home) | [Suivant](Paranoiaque)

# Créature de Braitenberg : Indécis

## Description

Le robot **avance** tant qu’il ne _détecte aucun objet_. Lorsqu’un _objet est détecté_, il **recule**. Lorsqu’il se trouve à une _certaine distance_, le robot **oscille entre marche avant et marche arrière**.

## Thymio VPL

![Configuration](https://github.com/Bugnon/oc-2018/blob/master/img/Indécis.png?raw=true)

Le Thymio démarre et avance lorsque l'on appuie sur le bouton avant. Dès qu'il repère un obstacle, il commence à reculer et lance un timer, qui le fait s'avancer à nouveau une fois qu'il est terminé, en boucle. 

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
		motor.left.target = 300
		motor.right.target = 300
		new_state[0] = 1
		emit pair_run 0
	end

	call math.copy(state, new_state)
	callsub display_state


onevent prox
	when prox.horizontal[2] >= 825 do
		if state[0] == 1 then
			new_state[0] = 0
			new_state[1] = 1
			timer.period[0] = 750
			motor.left.target = -300
			motor.right.target = -300
			emit pair_run 1
		end
	end

	call math.copy(state, new_state)
	callsub display_state


onevent timer0
	timer.period[0] = 0
	if state[1] == 1 then
		motor.left.target = 250
		motor.right.target = 250
		new_state[0] = 1
		new_state[1] = 0
		emit pair_run 2
	end

	call math.copy(state, new_state)
	callsub display_state
```