En esta página se recoge, a modo de memoria, el desarrollo de las pruebas de rendimiento correspondientes al trabajo de la asignatura Arquitectura para Software como Servicio, del Máster en Ingeniería del Software: Cloud, Datos y Gestión TI de la Universidad de Sevilla.

A continuación, se presenta los escenarios planteados y los resultados obtenidos.

## Introducción
Las pruebas de rendimiento determinan la capacidad de respuesta del sistema ante diferentes situaciones de carga y estrés. Gracias a estas también se puede conocer dónde hay posibles puntos de mejora en el código fuente, aspecto primordial si queremos optimizar recursos y tiempo empleado. 

Sin embargo, en el momento de ejecución de los test de carga en la asignatura, se observa que el principal problema que ocasiona dificultades en el sistema para dar respuesta con un rendimiento adecuado son los datos. Aquí entran en juego funcionalidades incorporadas en Gatling, de modo que podemos configurar un escenario de pruebas lo más real posible. Gracias a los "feeders", se pueden introducir grandes volúmenes de datos que permiten que la mayoría de las peticiones puedan satisfacerse. 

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



## Referencias 
Para la configuración de los datos para las pruebas de rendimiento se ha tomado de referencia la información proporcionada en la documentación de Gatling, [Feeders](https://gatling.io/docs/gatling/reference/current/core/session/feeder/). En cuanto a la generación de datos de pruebas se emplea [Mockaroo](https://www.mockaroo.com/).