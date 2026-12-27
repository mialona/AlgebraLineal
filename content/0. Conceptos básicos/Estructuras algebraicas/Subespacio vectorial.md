---
title: Subespacio vectorial
---
Un [[Espacio vectorial|espacio vectorial]] $S$ contenido dentro de otro espacio vectorial $V$, cuya suma y producto por escalar son los heredados de $V$, se llama ==subespacio vectorial== y se denota como 
$$
	S \leq V
$$

>[!example] Proposición
>Sea $f : V \rightarrow W$ [[Aplicación lineal|lineal]] y $S \leq V$, $T \leq W$, se tiene que $f(S) \leq W$ y $f^{-1}(T) \leq V$

>[!example] Proposición
>Sea $V$ un espacio vectorial y $S$ un subconjunto entonces, $S$ es un subespacio vectorial si y solo si verifica las siguientes tres propiedades
>- $S\neq \emptyset$.
>- $u+v\in S$ para todo $u,v\in S$.
>- $\alpha\cdot u\in S$ para todo $\alpha\in\mathbb{F}$ y $u\in S$.

>[!warning] Observación
>- La propiedad $S\neq\emptyset$ equivale a $0\in S$.
>- Las otras dos propiedades se pueden fusionar en una sola propiedad
>$$
>\alpha\cdot u+\beta\cdot v\in S,
>$$
>para todo $\alpha,\beta\in\mathbb{F}$ y $u,v\in S$.