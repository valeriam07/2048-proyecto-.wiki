A continuación se encuentra la explicación de los algoritmos desarrollados:

**[Orden Cronológico]**

**_Parte grafica:_**
Al iniciar el proyecto primero se desarrolló la parte grafica del Login, para esto se uso `tkinter` como herramienta de interfaz grafica. Este proceso requirió de mucha búsqueda e investigación de las funciones propias de la misma. Para esta parte se creo la ventana inicial, el guardado de los usuarios con las funciones propias `abrir()`, `cargar()` y` escribir()` que modificaban un archivo de texto, el uso de `messagebox`, y el leaderboard el cual guardaba y reconocía los nombres de los usuarios registrados previamente. Posteriormente se creo una segunda ventana para la selección de la base, sin embargo por cambios en proyecto esta parte no se utilizo.


**_Inicio de la matriz:_**
Para el comienzo de la parte lógica, se creo una matriz de 4x4 definida globalmente como m1, la cual estaba rellena únicamente por 0. Al jugar el juego original nos damos cuenta que al comienzo salen dos números aleatorios entre 2 y 4, en esta ocasión se uso una función llamada `rand()`, la cual se encarga de seleccionar un numero aleatorio en un rango. Además de usar esta función para los números, había que escoger una posición aleatoria donde se reemplazaran los 0 por el numero generado. Por lo tanto se utilizo para un numero entre 0 y 3, guardado en la variable i y otra en la j, los cuales eran los subíndices de la matriz, y así para la segunda posición. Luego se comparan los números obtenidos en caso de que sea la misma position mediante la function `igual()`. Posteriormente para el funcionamiento se pasa a analizar la base
elegida que se encuentra en un input descrito posteriormente.


**_Teclas:_**
En esta parte también se requería del uso de interfaz grafica, por lo cual también se uso tkinter. En este caso para que funcionara se necesitaba una ventana abierta donde las teclas pudieran reaccionar y llevar a las funciones correspondientes dependiendo de la dirección mediante la función del mismo nombre. A partir de la función principal del teclado, llamada `teclas()`, se derivaban 4 funciones, una para cada dirección, que en este caso fueron, `izquierda()`, `derecha()`,`down()` y `up()`. Esencialmente cada una de estas realiza el mismo trabajo pero inicia por partes distintas de la matriz, esto para recorrerla en orden de dirección. Luego se definió que se necesitaba mantener a ventana abierta para poder continuar el uso de las teclas, como adicional, se agrego una parte grafica con botones y labels para decorar.

_**Bases:**_
Para las diferentes bases se necesitó crear un conversor desde la matriz decimal a la matriz en la base y de la base a decimal. Esto con el propósito de poder usar las funciones asignadas a cada dirección para operar la matriz en decimal.
En esta categoría se encontraba por ejemplo: `mBin()`,`mOct()`,`mHex()`,`mDec()`, y con sus respectivas funciones para cambiar cada numero como: `oct_a_dec()`, `convDec()`, `convBin()`,` hex_a_dec()`,entre otras. Por esta razón se creo una función que analice en que base se esta jugando y pasar la matriz a decimal a la hora de realizar cualquier movimiento o tocar cualquier tecla, esta con el nombre de `base()` y la opuesta de nombre `base_a_Dec()`. Así según el flujo se opera la matriz siempre estando en decimal y finalmente se llama a una función que manda a convertir la matriz de decimal a la base elegida para realizar la impresión. 

_**Menu en consola:**_
Finalmente luego de que el proyecto recibiera algunos cambios se opto por pasar la parte previamente realizada en la interfaz grafica del Login a la consola. Muchas de las funciones se utilizaron en el nuevo menu, solamente con pequeños cambios. Las funciones para el archivo de texto se mantuvieron, así como las que previamente eran `messagebox `se cambiaron por prints. Y para ingresar la información se utilizaron dos inputs, el primero para el nombre de usuario, y el segundo para la base. En esta segunda se definió una variable global llamada b, haciendo referencia a la base, la cual es usada para los análisis mencionados con anterioridad.