# Robotica-Movil


## Práctica 1: MOVIMIENTO DE UNA RUMBA POR UNA MÁQUINA DE ESTADOS
**Objetivo de la práctica**
<p>
El objetivo de nuestra práctica es crear una máquina de estados para un robot roomba; crear un algoritmo de cobertura.
</p>
<p>
Lo que tiene que hacer la rumba es limpiar la mayor cantidad de superficie posible, de una habitación en la que nuestro dispositivo no conoce el mapa,
entonces se va a ir moviendo por la habitación y se irá chocando con algunos obstáculos, entonces lo que tenemos que hacer es cambiar el destino de este 
hacía otra dirección y que siga recorriendo el mapa, limpiando más superficie.
</p>
<p>
En esta práctica no podemos hacer uso del Bumper, ni tampoco timesleep.
</p>

**Explicación del movimiento**
<p>
Yo he creado un tipo de movimiento, que es totalmente aleatorio para que evite repetir las menores zonas posibles, ya que por ejemplo había probado primero con un movimiento en espiral pero veía que ocupaba pocas zonas durante demasiado tiempo, entonces el movimiento que he optado por hacer es lineal.
</p>
<p>
El robot primero se mueve en una dirección lineal, mientras los 180 grados del laser van comprobando su distancia y en el momento en el que uno de ellos llega a una distancia de 0,3; siendo esta la distancia límite que he optado por poner para que el robot no reciba un choque tan brusco, empieza a retroceder y a girar; el giro cambia dependiendo de si el ángulo es par o impar, entonces esto me ha ayudado a que pueda coger superficie de algunos huecos y que a su vez pueda salir sin tener muchas dificultades.
</p>
<p>
Partes positivas que podría destacar, por ejemplo el robot, utilizando este movimiento, lleva recorrido más o menos 45% y solo lleva 19 minutos del Real Time.
</p>
<p>
El único problema que le puedo ver es que sea a lo mejor el movimiento, demasiado aleatorio, ya que según el ángulo que pille en ese momento hará un tipo de rotación o hará otra, entonces hay veces en las que pueda recorrer más y en otras ocasiones menos.
</p>


<img width="1161" height="944" alt="Screenshot from 2026-10-05 20-23-11" src="https://github.com/user-attachments/assets/151d9941-2cb3-460a-aeb7-7107fdee51a2" />



**Explicación resumida del código**
<p>
Antes de empezar, pude solucionar lo del problema con los láseres, poniendo un if para comprobarlo con respecto al tamaño del array.

Lo que he creado es una máquina de estado que solo consta de tres partes:


  -RECTO

  
  -MOVIMIENTO DERECHO


  -MOVIMIENTO IZQUIERDO

Como he comentado anteriormente el robot comienza en estado RECTO, entonces este se mueve únicamente con velocidad v en línea recta, hasta que llegue algún obstáculo y tengan una distancia de 0.3, en ese instante se comprueba el ángulo, y vemos si es par o si es impar con una división, supongamos que el ángulo que ha salido es par, entonces en ese caso el robot tendría una velocidad de retroceso junto con una velocidad de giro, como es par sale MOVIMIENTO IZQUIERDO, por lo que el robot empezará a rotar, como el propio estado indica, a la izquierda, luego esta rotación tiene una duración de un segundo, en el momento en el que la diferencia del tiempo inicial de choque, con el segundo que nos encontramos en ese instante salga que es mayor que el segundo pasamos de nuevo al movimiento lineal y así sucesivamente.
</p>

**Pequeña demostración del movimiento del robot**

[Screencast from 2026-10-05 20-42-09.webm](https://github.com/user-attachments/assets/eabfcfea-0289-4b24-b344-264f5e6c722a)


**Nota sobre el video**: parece que el video va con un poco de delay, pero en el ordenador el movimiento del robot se ve más limpio.



**Problemas que me he encontrado**
<p>
Estoy teniendo problemas con los láseres, entonces cuando comparo datos de los láseres o quiero acceder a uno en concreto de ellos, no funciona el programa, ya que no llega a ese x número de datos del array y no he encontrado ningún tipo de restricción para evitar este fallo, entonces me ha ralentizado mucho a la hora de realizar el código.

Resulta que hay veces que el robot, no se porque motivo, no coge datos de ningún tipo, entonces cuando veo la información que guarda por ejemplo laser data me dice que por ejemplo su rango max y min son ambos cero, que el array de los valores también es cero...
</p>

<img width="450" height="95" alt="Screenshot from 2026-10-02 14-22-40" src="https://github.com/user-attachments/assets/69dc84b8-4e3d-469c-ae0d-41f79b5bd749" />
<p>
Otro problema que me he encontrado, que creo que ya es del servidor, es que el mapa del simulador no coincide con el esquema de la casa, el tamaño de las paredes y de los muebles no coinciden con los originales, falta una pared de la casa... Entonces yo no sé si esto se hace queriendo o simplemente es un fallo o un problema de la app
</p>


## Práctica 2: MOVIMIENTO DE UN COCHE SIGUIENDO UNA LÍNEA

**Objetivo de la práctica**
<p>
En esta práctica tenemos un coche de fórmula 1, el cual tiene que recorrer un circuito, siguiendo una línea.

En esta práctica aprenderemos a utilizar la cámara, también usaremos ejecuciones basadas en eventos y haremos uso de los cálculos de error (P, PD, PID).
</p>

**Explicación de la detección del color**
<p>
Para que el coche se pueda mover por el circuito, este tiene que seguir una línea roja que hay en el centro de la pista, entonces lo primero que tenemos que hacer es que el coche solamente detecte la línea a través de su color para poder seguirla y también para poder medir la distancia que tiene de ella.

Entonces he creado un filtro de color, que se basa en las dos tonalidades de rojo, ya que en la gama de colores el rojo es el primero y el último entonces he cogido los dos para evitar algun problema, creando una mascara en la que se aplican las dos tonalidades sobre la imagen.

Y tras aplicar la máscara en la imagen el resultado que obtenemos del mapa es el de la imagen superior: 


<img width="1082" height="929" alt="Screenshot from 2026-10-13 17-56-22" src="https://github.com/user-attachments/assets/344a92e7-2414-4c27-a2fb-9e2edd988238" />
</p>

**Explicación del movimiento**
<p>
Entonces ya una vez que tenemos la línea detectada, podemos comenzar con el movimiento del coche

Primero he encontrado el centro de la imagen haciendo uso de una función que pertenece a una de las variables para poder saber el ancho de la imagen y he calculado la mitad, luego tengo otra variable que ubica el centro de los pixeles y tras hacer una operación sacó la distancia que tiene el coche con el centro.

Una vez que tenemos la distancia he puesto un rango de distancia que puede tener el coche con respecto la línea, siendo este rango 10, entonces en el momento en el que el coche supera esa distancia tiene que doblar a la izquierda o a la derecha dependiendo del caso, izquierda si el valor del rango es menor que -10, es negativo porque el eje central es la línea roja entonces los puntos que están en un lado y otro son los mismos pero con el signo cambiado, por lo que si el coche también si supera el rango de 10 tendría que hacer el movimiento opuesto.
</p>

**Explicación resumida del código**
<p>
Primero he creado una máquina de estados para en el caso en el que el coche no encuentre la línea de primeras gire, entonces el coche comienza con el estado VEO_LA_LINEA, pero si no ve nada de la linea se cambia al estado NO_VEO_LA_LINEA, este comienza a girar hasta que llega a un mínimo, para que se considere que el coche ve bien la línea, se cambia el estado y este continua con el camino.

Para explicar el movimiento del coche, teniendo en cuenta lo anterior, he creado un if para cada uno de los casos, uno para el movimiento lineal otro para el giro izquierdo y otro para el giro derecho.

Para obtener la velocidad de los distintos movimientos he creado una velocidad basándose en la P del PID, la ecuación es:

Vf = K*dist + vel

La k es una constante, dist es la distancia del coche respecto a la línea y luego a esto se le suma la velocidad 

Para el movimiento lineal le añado un valor inicial de velocidad de 10, tiene una velocidad de giro de cero ya que sigue un movimiento lineal. Luego para los movimientos de giro, les he puesto como valor inicial para la velocidad de giro 0, para que gire lo justo y necesario que necesite según la constante y la distancia y a estos movimientos de giro le he añadido una velocidad de giro de 8, he optado porque sea menor que la anterior, por el peligro que a pueda salir de las curvas por tener demasiada velocidad lineal.
</p>

**Video de ejemplo del movimiento del coche**



[Screencast from 2026-10-13 22-01-35.webm](https://github.com/user-attachments/assets/8ac88063-ab51-4625-897c-402b3765542d)





[Screencast from 2026-10-15 12-29-57.webm](https://github.com/user-attachments/assets/fd00dd31-f23a-4164-a93f-0e03fd25c604)




**Nota del video**: En estos videos me pasa como en el anterior, que el video va con demasiado delay pero en verdad, en el simulador, no se ve de esta forma, el movimiento del coche es mucho más fluido en el simulador.



**Ejemplo de como se vería en realidad**





[20261015_123735_1.webm](https://github.com/user-attachments/assets/ee6440f1-ba38-40e2-bce9-373c0726f1bd)





Este es un ejemplo de como se ve en simulador el movimiento en las curvas



**Problemas que me he encontrado a la hora de hacer la practica**
<p>
El principal problema que me he podido encontrar es a la hora de encontrar la K, ya que este es un valor constante el cual se obtiene a base de hacer muchas pruebas, entonces se tarda mucho en encontrar un valor que pueda ser idóneo para el movimiento.
</p>


## Práctica 3: MOVIMIENTO DE UN COCHE Y ESQUIVANDO OBSTÁCULOS MEDIANTE FUERZAS
**Objetivo de la práctica**
<p>
El objetivo de este ejercicio es implementar la lógica del algoritmo de navegación VFF
  
Los objetos, que son los diferentes obstaculos, van a generar una fuerza repulsiva contra el robot y el destino, todo lo contrario, creara una fuerza de atracción que tirara del coche hasta este punto.

Los distintos objetivos a tratar son:

  - Que el coche vaya lo más rapido posible

  - Que el coche escoja la ruta que es más segura

  - Evitar los obstaculos que están en movimiento

  - Y que tenga robustez en aquellos casos en los que el robot este indeciso de por donde poder tirar, es decir, en los casos en los que la suma de los vectores de 0  
</p>

**Explicación del movimiento**
<p>
El movimiento que tiene que hacer el coche es el siguiente, tiene que seguir un circuito de fórmula uno y se va a ir encontrando con una serie de obstáculos, que debe esquivar y aquí es cuando entran las fuerzas.

Hay tres fuerzas que utilizamos, la atractiva, repulsiva y por último la resultante; la cual es una combinación de ambas fuerzas.

FUERZA ATRACTIVA

Esta fuerza, es generada a partir de los distintos checkpoints que genera el mapa local, los cuales son una serie de puntos que da el programa y por los cuales el robot debe de ir pasando y este punto atrae al robot para que se acerque a él generando una fuerza sobre este. 

FUERZA REPULSIVA

Esta fuerza es la que se genera a partir de los distintos obstáculos, básicamente lo que hace es que el coche los rechacen, para que de esta forma tome por un camino y haga un tipo de giro con una velocidad u otra... Los láseres del robot son los que se encargan de detectar estos obstáculos y conforme nos vamos acercando a ellos, la flecha se hace cada vez más grande, aquí también entran las paredes, no son igual de fuertes que cuando nuestro coche se encuentra con otro, pero se tienen en cuenta, en unos rangos del láser, concretamente en los láseres menores de 30 y mayores de 150 grados, sin tener a ellos encuenta.

FUERZA RESULTANTE

Es la fuerza que sigue el robot, la que marca la orientación del movimiento del robot y surge de la diferencia de las dos anteriores.

Entonces el coche se irá moviendo a lo largo de la pista, con una velocidad de giro y lineal, que irán orquestando estas fuerzas.
</p>

<img width="537" height="316" alt="Screenshot from 2026-10-26 22-48-58" src="https://github.com/user-attachments/assets/6a0636ef-b740-4504-a53e-19b008ab4610" />

En esta imagen podemos ver las distintas fuerzas, siendo la roja la fuerza repulsiva, la verde la atractiva y la negra la resultante.

**Explicación resumida del código**
<p>
Primero con una función sacamos los targets, que vienen dados por el código, para indicar al robot por los distintos puntos que debe de ir pasando, cuando tenemos ese punto  y la distancia del coche a este, obtenemos un valor que nos ayudará a obtener la fuerza atractiva del robot.

Mientras que este circula, los 180 láseres del coche van mirando los distintos obstáculos con los que se va encontrando por el camino y va midiendo la distancia que tiene con ellos, una vez que la distancia alcanza un umbral, lo tenemos en cuenta para poder calcular la fuerza repulsiva, también importa porque láser entra la información, ya que dependiendo de porque láser se ha medido, se considera que es una pared o bien que es un obstáculo que le viene de frente, los rangos que he puesto los he indicado en el apartado anterior, entonces según por donde entre se le da una repulsividad u otra.

Ya tenemos la fuerza atractiva,  la repulsiva, tenemos entonces la resultante, la que nos marcará el movimiento del robot.

Luego las velocidades se irán regulando con las fuerzas, por ejemplo la velocidad de giro, depende de la fuerza resultante, puesto que esta es la que nos indica la orientación y por lo tanto nos dice si el coche necesita girar o no y luego a esta se le multiplica un coeficiente para que el giro sea más natural y de esta forma no oscile o no sea un giro demasiado brusco, como esta constante hay muchas más, la velocidad lineal mientras tanto la sacamos de una operación, que es una resta, el coche tiene una velocidad predeterminada, en mi caso de 6, y a este valor lo que hacemos es restar la velocidad angular a la que le multiplicó otra constante para que haga lo mismo que con la de giro, este cálculo es para cuando gire, sea menor la velocidad lineal.

Una vez que el coche se acerca al check point, no cuando llegue ya que entonces el coche frenaría, por lo tanto estaría todo el rato frena, arranca, frena, arranca… Y eso no es lo que queremos, queremos que sea un movimiento fluido, entonces creamos un radio por así decirlo y si alcanza ese radio, se daría como true de que el coche ha llegado al punto y evitamos que de esta forma que pare y que siga su camino de forma normal y a continuación se generaría el próximo punto.

Y así sucesivamente hasta llegar al punto final dando por concluida la misión.
</p>


**Video de ejemplo del movimiento del coche**

Ahora pondre algunos videos de como pasa el coche alguno de los obstaculos de la pista:


[Screencast from 2026-10-27 18-01-10.webm](https://github.com/user-attachments/assets/d28ceb1c-e8fe-474a-8699-1db4707bc3a4)







[Screencast from 2026-10-27 18-04-20.webm](https://github.com/user-attachments/assets/d6607495-04a0-4f0f-b561-a9becb2eada0)








[Screencast from 2026-10-27 18-02-53.webm](https://github.com/user-attachments/assets/cb1621c5-c7a3-408c-aa8f-e01e219b3a7e)





Nota acerca de los videos: Como en las anteriores, no se ve bien representando como es el movimiento orignal de mi coche en video ya que en el video va con demasiado delay

**Problemas con los que me he encontrado**
<p>
Pues al igual que la anterior práctica, que encontrar los valores de las distintas constantes me ha costado muchísimo, ya que si tocaba un valor por la oscilación, ahora de repente se chocó y ahora a corregir para que no se choque y eso creo que ha sido lo que me ha podido retrasar más a la hora de hacer la práctica, luego también el encontrar una velocidad buena para el coche, creo que seria lo que me ha costado más.
</p>


## Práctica 4: NAVEGACIÓN GLOBAL

**Objetivos de esta prácica**
<p>
En esta práctica tendremos que crear un coche autónomo, este coche, solo conociendo cual es su origen y su destino, debe de calcular una trayectoria para ver cual es el mejor camino para llegar a su destino, para ello haremos uso de mapas globales, al contrario que en la práctica anterior.
</p>

**Explicación del algoritmo**
<p>
Mi programa se "divide" en tres bloques, en primer lugar tenemos el mapeado global, luego el calculo de la trayectoria y por ultimo el moviemiento del coche.
</p>

*Mapeado Global*
<p>
Nosotros disponemos de un primer mapa el cual es una matriz que está formada por números y cada número nos da un tipo de información, diciéndonos si es un obstáculo, siendo este el 255, o si es una calle, siendo este el 0.




  
  <img width="507" height="470" alt="Screenshot from 2026-11-15 14-31-00" src="https://github.com/user-attachments/assets/c6d8f4cb-4462-4d38-98af-019dafef5035" />

Esta matriz nosotros se la tenemos que pasar a nuestro coche, pero lo primero que haremos será traducirla para luego calcular la trayectoria de este. 

Entonces, lo primero que yo hago antes del mapeado que tendrá el coche es crear una zona de penalización, para evitar que el coche se acerque tanto a las paredes, lo que hago es recorrer la matriz, el bucle encuentra un obstáculo, me desplazo tanto en fila como en columna de -n, siendo n la cota de penalización hasta n posiciones, (-n ... n), y a esa casilla le asignó un peso muy grande, y está numpy de penalización luego se tendrá en cuenta a la hora de calcular el resto de pesos de las casillas.

Una vez listo lo anterior, comenzamos con el mapeado, primero le decimos al coche el destino al que queremos que vaya y una vez lo tenemos creamos una onda expansiva alrededor de este la cual va ir asignando los distintos pesos a las casillas, la casilla del destino tiene valor cero y luego creamos ocho movimientos, siguiendo los puntos cardinales, y dependiendo de cuántas casillas se mueva irá aumentando, si son los 4 verticales sus pesos irán creciendo 1 unidad y los diagonales en 1.4, en el caso en el que nos topemos con una casilla que esté cerca de un obstáculo le sumamos un extra a ese peso, el de la penalización, y si es un obstáculo, no se tiene en cuenta. Hemos ido guardando estas posiciones de las casillas en una pila, FIFO, para ahora comprobarlas haciendo el círculo más grande y así sucesivamente hasta terminar el mapa.

Ya hemos terminado el mapa, entonces le pasamos la matriz imagen al robot con todos los pesos.

Si se cambia la posición durante el recorrido, no pasa nada, el coche sigue su movimiento mientras se recalcula el nuevo recorrido y una vez que este lo tiene listo toma este nuevo recorrido.
</p>

**Ejemplo de como se ve el mapeado con la onda de pesos**


<img width="507" height="470" alt="Screenshot from 2026-11-15 15-03-38" src="https://github.com/user-attachments/assets/47b749a0-b143-48ea-b865-5604f06d67ae" />


<img width="507" height="470" alt="Screenshot from 2026-11-15 15-10-21" src="https://github.com/user-attachments/assets/2bddcbb5-a43f-4780-a6c1-42afb3a9053d" />

*Como se puede ver lo que se muestra con una mayor intensidad es el destino y con menos intensidad es lo que está muy lejano de este*

<p>
Ahora comienza el segundo bloque del algoritmo, el cálculo de la trayectoria, este no sigue una idea muy distinta al anterior, ahora lo que hacemos es el mismo bucle de movimiento alrededor de la posición del coche, el de los ocho movimientos, cogemos la casilla con menor peso, la guardamos y la tomamos como centro para el siguiente bucle, así sucesivamente hasta llegar a la ubicación del destino.

La trayectoria la podemos ver también en las imágenes anteriores, la linea de color verde

Y por último el movimiento del coche, que es casi igual que el de la práctica anterior cambiando algunas cosillas, vamos extrayendo las casillas del camino del coche y lo que hacemos es transformar los valores de la columna fila, a x e y, calculamos la distancia que hay de este punto a la posición del coche y con esa distancia resultante sacamos un ajuste como en la práctica anterior para ver si el coche debería de girar en un sentido o en otro y con la fórmula de la velocidad de la otra práctica tenemos la velocidad lineal y la de rotación simplemente con la resultante. 

También he incorporado un radio de distancia en el coche, para que se modifique el destino antes de que llegase a el destino ya que sino no tendría un movimiento natural  y luego he tenido en cuenta la distancia que tiene el coche con el destino final, para cuando el coche tenga la misma posición o la supere, este frene.
</p>

**Video de distintos casos**





[Screencast from 2026-11-18 23-07-01.webm](https://github.com/user-attachments/assets/e285cb5a-9e9d-4f99-9845-41d83b470c70)




**Problemas que he tenido en esta practica**
<p>
Los principales problemas que he tenido en esta práctica aparte de calcular el peso, es que el algoritmo tarda mucho en cargar, es decir, como mi código está formado por demasiados bucles hace que sea lento y que por lo tanto si por ejemplo decidiese cambiar de destino durante la ejecución, este tarda mucho en cargar la nueva.
</p>





## Práctica 5: MAPEO LASER
**Objetivo de la práctica**
<p>
Desarrollar un algoritmo de navegación que permita a un robot explorar de forma autónoma un entorno de almacén mientras genera un mapa con un sensor laser LIDAR.

Este debe ser capaz de:
  - Perciba los obstáculos y el espacio libre mediante mediciones láser

  - Construir y actualizar un mapa del entorno mientras se mueve

  - Navegar de forma segura sin conocimiento previo del medio ambiente

  - Continúe la exploración hasta que el área alcanzable esté suficientemente cubierta
</p>

**Explicación del algoritmo**
<p>
  En esta práctica, como he explicado anteriormente lo que tenemos que hacer es que la rumba se mueva por el almacén y este vaya creando a su vez el mapa.
  Entonces para esto he creado una serie de pesos, el peso desconocido, libre y ocupado; los valores que he seguido son los valores de la teoría menos el desconocido el cual toma un valor de 150.

  Lo primero que hago es crear el mapa, el cual lo inicializo con valor desconocido todas las casillas y luego el robot mientras que se va moviendo va soltando los distintos pesos, como semillas, aplicando el valor de libre o el valor de ocupado.

  Para ello voy comprobando en un bucle todos los láseres que tienen el robot, he puesto una medida límite para que se pinte esa zona de alcance, si hay un valor, que mide algún rayo, que sea menor que el del rango estipulado, significa que hay un obstáculo, entonces por ejemplo en este caso lo que hago es que relleno todos los valores menores que la medida de espacio libre y una vez que alcanza la medida del láser, nos saldríamos de ese bucle el cual ha pintado el libre para poner la de ocupado y todo lo que hay detrás de este no se pintaría dejándolo por desconocido. Y en el caso en el que el rango del láser tenga la misma medida que el límite estipulado se llena de peso libre.

</p>

<img width="194" height="222" alt="Screenshot from 2026-12-02 22-29-41" src="https://github.com/user-attachments/assets/d3a4eb63-1435-4c2d-9c2a-d696dd992d2c" />

*En esta imagen podemos ver que el espacio gris seria lo desconocido, lo blanco es un espacio libre y luego lo que esta de color negro seria los limites de los obstaculos, y detras de estos se mantiene gris ya que es desconocido para nosotros*

<p>
  Luego en lo que respecta a el movimiento, es un movimiento aleatorio, el cual empieza con el robot moviéndose en línea recta luego para que este no se choque con los objetos o las paredes le he puesto un límite y cuando lo alcanza este se gira a la izquierda o a la derecha, dependiendo de en que parte tiene más espacio de movimiento, y aparte de tener una velocidad de giro también lleva una velocidad de retroceso, por lo que el destino es aleatorio, luego para que no choque tampoco por la parte de atrás le he puesto otro límite, más pequeño que el anterior.
</p>

[Screencast from 2026-12-02 22-42-08.webm](https://github.com/user-attachments/assets/f687cd90-33dc-4a61-b766-63ed7e87636f)




[Screencast From 2026-12-03 16-57-03.webm](https://github.com/user-attachments/assets/410c8cb2-68cf-447c-833c-fdea0a2b67f3)




*Aquí podemos ver un breve ejemplo de lo que sería el movimiento*



<img width="720" height="405" alt="Screenshot from 2026-12-03 18-20-16" src="https://github.com/user-attachments/assets/3b45dabf-beed-4d1f-bea8-deecac04a327" />



*Imagen del mapeado*

**Problemas con la practica**
<p>
Los problemas que he tenido son la odometría y el movimiento del robot, ya que por ejemplo la odometría tiene demasiado ruido, considero que es por la capacidad de mi ordenador, ya que si lo miro en otros dispositivos funciona mejor, y luego el movimiento al ser demasiado aleatorio hace que pueda tener el robot alguna complicación para poder hacer algunos mapas en poco tiempo.
</p>


## Práctica 6: LOCALIZACIÓN DE UN ROBOT USANDO EL ALGORITMO DE MONTECARLO ADAPTIVO SE CIERRA
**Objetivo de la práctica**
<p>
  En esta práctica lo que tenemos que hacer es poder ubicar un robot, es decir, el robot se va a ir moviendo por lo largo del mapa, pero no tiene constancia de su posición, entonces luego tenemos una serie de particulas las cuales van analizando el terreno y aquellas particulas que tengan mayor pesos, seran las que tengan unos datos parecidos a el robot en ese momento y estos datos se van acumulando, de esta forma las particulas se iran agrupando acercandose al robot, hasta que llega un punto en el que lo rodean y en ese momento ya tenemos los datos más parecidos a la posición del robot. 
</p>
**Explicación del algoritmo**

**Problemas que he tenido en esta practica**
