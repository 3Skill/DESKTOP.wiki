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
![Diagram de Fluxe](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vpbc6M2GP01fnQGSeDLY%2BJNujvTdjLrzjTtS0cBBbMVyBVibe%2BvrwTiIoRjJ8HYm7x4pM9CoHO%2BO4zQIt7%2BwvF69RsLCB1BJ9iO0KcRhLOJJ3%2BVYFcI3Om8EIQ8CgoRqAXL6AfRQkdLsyggqbFQMEZFtDaFPksS4gtDhjlnG3PZE6PmXdc4JJZg6WNqS%2F%2BMArHSx4LTWv6ZROGqvDOY6PPFuFysT5KucMA2DRG6HaEFZ0wUo3i7IFRhV%2BJSXHe359%2FqwThJxDEXjG%2FQ4unhIfrC8Vc%2B3vwj6N%2FjMSx2%2BY5ppg%2F8JYn8SD%2Bx2JUwyK0k4nJys1lFgizX2Ff%2FbCTnUrYSMZUzIId6P8IF2e59UFAdX6oNYTERfCeX6AuQqxHTKlMCuKnxB6Vs1cB%2BpmVYUx5WO9eoyIEG5gUgIQskG58kuFbaJmcJS4iJCWdZEhB1B6dCiASW3rXwkYqOeUjEMw%2FmduPYAMrrwKmUcUKxiL6bj9EFnr7DPYvkA1Y0uY5JE5i08E9Zxn2ir2oq5qGNnNZGBQ7WRjmX1bFfT69r0bsk6u40lkqe4BG6HsEJleDdPHI5CtVo%2FEdE4jVTvDGufjkJs0TgjpX3Us7S3G8J6VbUKFD7U5xzkK4zkqoLWxplKs0AVoc8kwWvy%2Bw8W53atPdmdtOzmN2lmBOc9mROFkEnNqd5r7SRbSQe1PjK07O%2FGv982jYnu5%2BV6r48Z5U1DUR1ebu265Tpk5%2FRPZ6z8oeF5wxxgnl%2BhFIitGvdfyVXHjMRpN4lVe43YBfnRStqm14UdXjRtrX35kUB%2BNBu1G0nE6%2B1LYQGti07Nb%2BN1%2BQHjnMTkPWOn%2FH0AjS%2Bla2jWVfe0EH4yfIGcJ58%2FVI0ftKXxnvuwBo%2Fs2mSqC%2F1lHGxYiFLML2tpS2u6jW%2FMrbWdH4jQux0ZwFngplkSxL5rpFhqGmVYqhJnWPks5cmGfI8Of7PHVzHg4P1Hph3K9obNWjimcTPBs4Yofuhie%2BdTzg1k5DpwAV1qc%2FN0JWWFW9GRRRjo2RuR7AVix%2BzdKDoZUJVOc9m9AIdzvtkzSYwscBb2v04eWJhgpEKzv4lC0ZlPlwFtaeI0pYI0yhM5NSXCBEpv1H4RTJjv9Z%2FxFEQ0H2dvq7Q%2BMaEuRV0OtKHSQf%2B7WysP%2FzttsPvdpb1bvB3gXth%2BNv9g7tI%2BnU7RAzYknYnppuYHZvknsxNlDfrq82yJxiC3oLh4eQGdlNwnizagz1l0W67sj91MmXX%2BwsWkqJq3B9zB68a4ZVpUl5X5B20boRz24KGTUOn06btjZ0rR3rn5w0wn90THkkMVDgxmqag2TKtGqhva5oekdbCY%2BsZ5HQryRttGbXqmfnA%2BS%2F6qeqZqsN%2B6cqyJz68tVgCprJM212PPY5fRla8ayxbqwXp%2FvuAWfd9at0rduw3GNiV2Nf6jaPjM86JL4fozo4IA1ZhsCx62gXr2aow%2BLGqMNjuIU7PXAXAj1WFwVk7HTo7AwhYcA8axIwQVke00zflSkQPBqR9nL4sIL00jrRyG%2BCYceTQeg8NEHaQXZwq63VS9XI4zWKcKG7029wzVyK26QEHnLsUQdAOP80X69ChRT1XvhH%2FL1N%2FC1nx89ECja5BjnaoxjfXCm2K03w%2FHuHH4iOk6pIwp8Nn9bInxuMsH56ZnAr1su%2BCjmTmdN8C2omB7Sffz8vFQ2%2BGju2KWEQO%2FIoJ9fsx2Xv8KgnN51dzaHpC75V0d%2B3VWxEup%2FVX08Xy%2BtNzdPs%2F)
