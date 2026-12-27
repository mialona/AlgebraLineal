Una ==matriz escalonada== es aquella en la que el número de ceros a la izquierda del primer elemento distinto de cero (llamado ==pivote==) aumenta en cada fila.

Una matriz está en forma ==escalonada reducida== (por filas) cuando cumple las condiciones de una matriz escalonada y, además, cada pivote es igual a $1$ y es el único número distinto de $0$ en su columna.

> [!info] Ejemplo
> Para transformar una matriz a forma escalonada reducida utilizamos el método de Gauss-Jordan.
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

La [[Base|base]] escalonada reducida de un [[Espacio vectorial|espacio vectorial]] total es la ==base canónica==.