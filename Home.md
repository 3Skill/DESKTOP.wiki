# Algorisme per puntuar els concursants

## Funcionament basic de l'algorisme

Aquest algorisme és necessari per poder calcular els punts que tindrà cada jugador per cada pregunta resposta correctament, una vegada acabades les preguntes, se sumaran els punts del jugador i és carregara un rànquing amb 1r, 2n y 3r. No hi ha una mínima possibilitat que hi hagui empat perquè es calcularan els punts amb el temps en mil·lisegons.

## Condicions, variables i fórmules

1. No encerta pregunta: En aquest cas el jugador no obtindrà cap punt de la resposta en qüestió.
2. Si encerta pregunta: Solament per haver encertat obtindrà la meitat dels punts de la resposta i després calcularem els punts restants segons les variables i fórmules següents.

Variables que hem de tenir en compte:
> x = Temps per pregunta<br>
> a = Punts per pregunta<br>
> t = Temps tardat a respondre<br>

Amb aquests variables podrem aconseguir calcula aquestes fórmules, que ens faran falta per poder calcular els punts:
> b = x/2 (punts per resposta correcta i punts totals per temps)<br>
> y = b/x (punts de descompte per segon perdut)<br>
> p = b - (t*y) (punts total guanyat per temps esmentat)<br>


## Diagrama de fluxe
# ![](https://github.com/3Skill/DESKTOP/blob/int/Untitled%20Diagram.drawio.png?raw=true)