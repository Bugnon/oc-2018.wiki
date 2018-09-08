[Précédent](avancer-jusque-au-mur) | [Home](Home) | [Suivant](robot-qui-danse)

# Exercice 7.1 : Avancer Pendant 3s

## Donnée

Écrivez un programme qui fasse **avancer** le robot à **vitesse maximale** pour **trois seconde** lorsque que le _bouton avant_ est touché ; puis qui fasse **reculer** le robot. Ajoutez une _paire événement-actions_ qui **arrête le mouvement** en touchant le _bouton central_.

## Thymio VPL

![Configuration](https://github.com/Bugnon/oc-2018/blob/master/img/7.1%20Avancer%203s.png?raw=true)

Lorsque le _bouton avant_ est appuyé, Thymio commence à **avancer**, créé un _état_ et un _timer_ démarre. Lorsque le _timer_ prend fin, si _l'état est activé_ alors Thymio **recule**. 
Si le _bouton central_ est appuyé, l'_état est réinitialisé_ pour empêcher tout futur **recul**, et Thymio **s'arrête**. 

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
		timer.period[0] = 3000
		motor.left.target = 500
		motor.right.target = 500
		new_state[0] = 1
		emit pair_run 0
	end

	when button.center == 1 do
		motor.left.target = 0
		motor.right.target = 0
		new_state[0] = 0
		emit pair_run 2
	end

	call math.copy(state, new_state)
	callsub display_state


onevent timer0
	timer.period[0] = 0
	if state[0] == 1 then
		motor.left.target = -500
		motor.right.target = -500
		emit pair_run 1
	end
```