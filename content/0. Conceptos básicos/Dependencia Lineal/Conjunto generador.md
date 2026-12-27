---
title: Conjunto generador
---
Diremos que un [[Conjunto de elementos|conjunto]] $A$ es un ==conjunto generador== o ==sistema generador== de un [[Espacio vectorial|espacio vectorial]] $V$ si $A\subseteq V$ y, además, todo $v \in V$ es [[Combinación lineal|combinación lineal]] de elementos de $A$.

Diremos que $V$ es ==finitamente generado== si existe un conjunto generador finito $\{v_1,\dots,v_n\}$.

>[!example] Proposición
> El conjunto $A$ es un sistema generador de $V$ si y solo si $V=\text{Gen }A$.

>[!tip] Técnica: Sistema generador $\leftrightarrow$ Ecuaciones implícitas
>Sea $S = \text{Gen}⟨v_1, \dots, v_n⟩ \leq V$ un subespacio vectorial expresado vía un sistema generador, podemos obtener unas ecuaciones implícitas viendo cuándo
>$$
>	v = \alpha_1 \cdot v_1 + \cdot + \alpha_n \cdot v_n
>$$
> es un sistema compatible. Y al revés, para obtener un sistema generador a partir de unas ecuaciones implícitas debemos resolverlas y descomponer la solución como una combinación lineal.