# Algorisme per puntuar els concursants

## Funcionament del algorisme
Aquest algorisme es necesari per poder calcular els punts que tindra cada jugador per cada pregunta resposta correctament, una vegada acabades les preguntes, es sumaran els punts del jugador, es cargara un ranking amb 1r,2n y 3r, pero si cap la posibiltat de empat 
## Variables y formules

Aquest algoritme serveix per puntuar els punts que consegueix el jugador per cada resposta, per poder saber els punts, tindrem que saber si el jugador a acertat o no.

1. No acerta pregunta: En aquest cas el jugador no obtindra ningun punt de la resposta en questio.
2. Si acerta pregunta: Solament per haber acertats obtindra la meitat dels punts de la resposta i despres calcularem els punts restants segons les variables i formulas seguents.

Variables que tenim que tenir en compte:
> x = Temps per pregunta<br>
> a = Punts per pregunta<br>
> t = Temps tardat en respondre<br>

Amb aquests variables podrem aconseguir calcula aquestes formulas, que ens faran falta per poder calcular els punts:
> b = x/2 (punts per resposta correcta i punts totals per temps)<br>
> y = b/x (punts de descompte per segon perdut)<br>
> p = b - (t*y) (punts total guanyat per temps esmentat)<br>


## Diagrama de fluxe

# ![](https://github.com/3Skill/DESKTOP/blob/int/Untitled%20Diagram.drawio.png?raw=true)