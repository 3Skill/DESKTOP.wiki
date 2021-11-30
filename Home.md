# Algorisme per puntuar els concursants


Aquest algoritme serveix per puntuar els punts que consegueix el jugador per cada respost, per poder saber els punts, tinrem que saber si el jugador a acertat o no.

1. No acerta pregunta: En aquest cas el jugador no obtindra ningun punt de la resposta en questio.
2. Si acerta pregunta: Solament per haber acertats obtindra la meitat dels punts de la resposta i despres calcularem els punts restants segons les variables i formulas seguents.

Variables que tenim que tenir en compte:
> x = Temps per pregunta<br>
> a = Punts per pregunta<br>
> t = Temps tardat en respondre<br>

Amb aquests variables podrem aconseguir les seguents formules:
> b = x/2 (punts per resposta correcta i punts totals per temps)<br>
> y = b/x (punts de descompte per segon perdut)<br>
> p = b - (t*y) (punts total guanyat per temps esmentat)<br>


## Diagrama de fluxe

![](https://github.com/3Skill/DESKTOP/blob/int/Untitled%20Diagram.drawio.png?raw=true)