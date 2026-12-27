---
title: Dimensión
---
>[!quote] Teorema. Existencia
>Sea $V$ un [[Espacio vectorial|espacio vectorial]] y $\mathcal{B}_1$ y $\mathcal{B}_2$ dos [[Base|bases]] de $V$ entonces existe una aplicación biyectiva $f\colon\mathcal{B}_1\to\mathcal{B}_2$.
>En particular, si $\mathcal{B}_1$ es infinita, lo mismo es cierto para $\mathcal{B}_2$, y si $\mathcal{B}_1$ tiene $n$ elementos, $\mathcal{B}_2$ también.

La ==dimensión== de un espacio vectorial $V$ es el tamaño de cualquiera de sus bases. Si $\mathcal{B}=\{v_1,\dots,v_n\}$ es base de $V$, denotaremos
$$
\text{dim }V=n.
$$
Y si $V$ tiene una base con infinitos elementos, escribiremos
$$
\text{dim }V=\infty.
$$

>[!warning] Observación
>Sea $S \leq V$ un [[Subespacio vectorial|subespacio]] definido por $n$ ecuaciones implícitas [[Familia libre|independientes]], entonces $\text{dim }S = \text{dim }V - n$. Es decir, cada ecuación implícita reduce en uno la dimensión. Podemos comprobar si un [[Sistema de ecuaciones lineales|sistema de ecuaciones lineales]] es independiente estudiando el [[Rango y traza de una matriz|rango]] de su matriz de coeficientes.

> [!info] Ejemplos
> - El espacio vectorial $\{0\}$ tiene dimensión cero y su base es $\{\} = \varnothing$.
> - La siguiente matriz de coeficientes define un subespacio 2-dimensional dentro de $\mathbb{R}^3$ .
> $$
> \begin{pmatrix}
> 1 & 2 & 0\\  
> 0 & 1 & -1\\
> 1 & 0 & 2  
> \end{pmatrix}
> \rightarrow
> \begin{pmatrix}
> 1 & 2 & 0\\  
> 0 & 1 & -1\\
> 0 & 0 & 0 
> \end{pmatrix}
> \rightarrow
> \begin{pmatrix}
> 1 & 0 & 2\\  
> 0 & 1 & -1\\
> 0 & 0 & 0 
> \end{pmatrix}
> $$
> No lo conocemos, pero vendrá definido por una ecuación implícita.