**Bugs y errores:**

A continuacion se presentan algunos errores principales, algunos que fueron solucionados y los que no:
Error con la operación de la matriz en otras bases para esta parte se intento varios métodos, primero se probo usando dos matrices iguales, una en decimal, la cual se usaba para la operaciones y otra en la base seleccionada, sin embargo esto fue cambiado mas adelante porque al editar una matriz se editaba la otra lo cual provocaba errores en las operaciones.

**`Error en la traducción de la matriz`**
En este caso se intento usar un convertidor individual para cada base, pero pronto se noto que el proceso era muy largo y no daba el resultado esperado. Por lo tanto se procedió al uso de un convertidor universal, pero este tampoco funcionó porque cada lenguaje tenia propiedades únicas dentro de la matriz entonces los números no se convertían apropiadamente. A causa de esto se opto por realizar los casos bases de cada numeración, que en cada una eran 12, lo cual reduciría el margen de error ya que eran las únicas opciones de números que podían aparecer en la matriz.


**`Errores de strings e ints`**
En la traducción de los números se usaba un algoritmo sencillo que cambiaba cada posición de la matriz, este operaba con `str e int`, en algunos casos se tuvo que cambiar debido a que el resultado no se obtenía bien por lo que se realizaban sumas de strings afectando los resultados. Este conflicto se presento principalmente para la base octal.


**`Error con el uso del teclado`**
A la hora de finalizar el proyecto surgió una problemática con el teclado ya que luego de tocar la pantalla o cualquier otra tecla los movimientos y direcciones se volvían inutilizables, luego de investigar el error se determino que era a causa de que la ventana de` tkinter` tenia el atributo `.withdraw` que es para que no se muestre. Acción que debía realizar para que el uso de las teclas sea continuo y no sea afectado por otras acciones en la consola. Para arreglarlo se le coloco una geometría y como aspecto adicional se usaron botones y labels con las instrucciones del teclado.



