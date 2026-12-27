---
title: Fórmula de la dimensión de la suma de subespacios
---
Dados dos [[Subespacio vectorial|subespacios]] $S$ y $T$ hay una fórmula sencilla que relaciona las [[Dimensión|dimensiones]] de $S$, $T$, la [[Suma de subespacios|suma]] $S+T$ y la [[Intersección de subespacios|intersección]] $S\cap T$.

>[!example] Proposición. Fórmula de la dimensión de la suma de subespacios
>$$\text{dim}(S+T)=\text{dim}\,S+\text{dim}\,T-\text{dim}(S\cap T).$$

>[!success] Corolario
>Sean $S,T\leq V$ tenemos que:
>- $\text{dim}(S+T)\leq\text{dim}\,V$,
>- $\text{dim}(S\cap T)\geq \text{dim}\,S+\text{dim}\,T-\text{dim}\,V$.

>[!tip] Técnica: Base de la suma a partir de base de la intersección
>Una forma de encontrar una [[Base|base]] de $S+T$ es:
>1. Calcular una base de $S\cap T$.
>2. Ampliar esta base hasta $S$ y hasta $T$.
>3. Unir, eliminando repetidos, ambas ampliaciones.
>De paso, esto nos da las dimensiones de cada parte.