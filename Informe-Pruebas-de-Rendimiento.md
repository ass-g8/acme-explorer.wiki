En esta página se recoge, a modo de memoria, el desarrollo de las pruebas de rendimiento correspondientes al trabajo de la asignatura Arquitectura para Software como Servicio, del Máster en Ingeniería del Software: Cloud, Datos y Gestión TI de la Universidad de Sevilla.

A continuación, se presenta los escenarios planteados y los resultados obtenidos.

## Introducción
Las pruebas de rendimiento determinan la capacidad de respuesta del sistema ante diferentes situaciones de carga y estrés. Gracias a estas también se puede conocer dónde hay posibles puntos de mejora en el código fuente, aspecto primordial si queremos optimizar recursos y tiempo empleado. 

Sin embargo, en el momento de ejecución de los test de carga en la asignatura, se observa que el principal cuestión que ocasiona dificultades en el sistema para dar respuesta con un rendimiento adecuado son los datos. Aquí entran en juego funcionalidades incorporadas en Gatling, de modo que podemos configurar un escenario de pruebas lo más real posible. Gracias a los "feeders", se pueden introducir grandes volúmenes de datos que permiten que la mayoría de las peticiones puedan satisfacerse. 

En el trabajo realizado en la asignatura se ha optado por realizar un hibrido, generando 10000 datos correctos y, entre 2500 y 40000 repetidos. Pudiendo detectar el mínimo número de usuarios concurrentes que el sistema no soporta y el máximo que el sistema soporta con un rendimiento adecuado.

## Definición de un problema concreto 
Con el fin de analizar correctamente el comportamiento del sistema se han planteado escenarios desde 5000 hasta 50000 usuarios concurrentes. Obteniendo que la aplicación soporta perfectamente 10000 usuarios con el rendimiento esperado. Sin embargo, a partir de los 20000, tras incluir muchos datos incorrectos, se provocan muchas peticiones fallidas, por lo que el sistema tiende a bloquearse. Además, se detecta que el principal cuello de botella en estas situaciones es la red.

Para el análisis que se plantea en la asignatura, se muestran dos ejecuciones que parecen ser los que dan respuesta al mínimo y máximo número de usuarios concurrentes.

### Ejecución 1
* Dos escenarios, donde el administrador crea un `Manager`, visita el `dashboard`, modifica la configuración y genera el `cube` y el explorer, crea un `Explorer`, busca una `trip`, hace `login` en el sistema y modifica un `application`. 
* 12500 usuarios concurrentes en 100 segundos.

### Ejecución 2
* Dos escenarios, donde el administrador crea un `Manager`, visita el `dashboard`, modifica la configuración y genera el `cube` y el explorer, crea un `Explorer`, busca una `trip`, hace `login` en el sistema y modifica un `application`. 
* 13500 usuarios concurrentes en 100 segundos.

## Diagnóstico
En el desarrollo y ejecución de los test de carga observamos que existen muchos factores que afectan al rendimiento del sistema, como por ejemplo un bucle de peticiones fallidas, los acceso continuados de escritura en la base de datos o incluso la lectura puede verse afectada según la cantidad de información que disponga en ese momento la base de datos (siendo una posible solución la paginación). Además de los recursos del servidor en el que se despliega el sistema o la base de datos que se emplea para almacenar la información. 

Teniendo en cuenta todo lo anterior, los resultados que se han obtenido son los siguientes.

### Mínimo número de usuarios concurrentes que el sistema NO soporta
Para responder a esta pregunta se han generado diferentes lanzamientos, aún así las capturas que se muestran a continuación son las de la ejecución número 2 anteriormente definida. 

Se determina que un número de usuarios concurrentes de 13500 o superior no es soportado por el sistema, ya que no cumple con los expectativas de rendimiento esperadas de 5 segundos de respuesta máxima y 1 segundo de respuesta media. En este caso, los valores de las estadísticas son respuesta máxima de casi 16 segundos y media de 3 segundos.

<img width="1038" alt="Screenshot 2023-03-20 at 10 57 43" src="https://user-images.githubusercontent.com/44238816/226308034-f20eb274-5b4d-4a04-add8-9f08ab25fa91.png">

En cuanto a las limitaciones hardware en la CPU, memoria, disco o red, se percibe que la red es el cuello de botella.

La CPU incrementa bastante pero no hasta el límite:
<img width="1311" alt="cpu" src="https://user-images.githubusercontent.com/44238816/226314579-930994f6-8a97-4afb-bbd5-6a8c88b5dd8b.png">

Observamos que la memoria se mantiene constante:
<img width="1310" alt="memory" src="https://user-images.githubusercontent.com/44238816/226312704-d658b027-0b6e-4301-b2c2-07158948f636.png">


Respecto al disco se mantiene:
<img width="1310" alt="disk" src="https://user-images.githubusercontent.com/44238816/226313086-440da639-3dbc-4a6f-bd98-610fb16352da.png">


Los resultados de la red son los que más sorprenden:
<img width="1320" alt="network" src="https://user-images.githubusercontent.com/44238816/226312293-257b79c5-dbfc-4fe0-99b6-18ed28086195.png">


### Máximo número de usuarios concurrentes que el sistema soporta
Para responder a esta pregunta se han generado diferentes lanzamientos, aún así las capturas que se muestran a continuación son las de la ejecución número 1 anteriormente definida. 

Se determina que un número de usuarios concurrentes de 12500 o menor es soportado por el sistema si la mayoría de las peticiones son correctas. Obteniendo un tiempo de respuesta máximo de aproximadamente 3 segundos y medio de menos de 1 segundo. 

<img width="1033" alt="Screenshot 2023-03-20 at 11 16 30" src="https://user-images.githubusercontent.com/44238816/226310862-b7ac4a97-1caf-4d01-b7ec-12ed70c9f189.png">

Siendo en este caso el cuello de botella la red igual que anteriormente.

<img width="1309" alt="memory12500" src="https://user-images.githubusercontent.com/44238816/226314363-82e4ad59-823a-4d9e-b14e-5be866dfdef9.png">

## Referencias 
Para la configuración de los datos para las pruebas de rendimiento se ha tomado de referencia la información proporcionada en la documentación de Gatling, [Feeders](https://gatling.io/docs/gatling/reference/current/core/session/feeder/). En cuanto a la generación de datos de pruebas se emplea [Mockaroo](https://www.mockaroo.com/).