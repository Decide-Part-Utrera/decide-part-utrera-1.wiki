# Apartados del documento 

### Indicadores del proyecto
Sobre la gestión interna de nuestro equipo, dos de los componentes aprobaron la asignatura y abandonaron el proyecto. Desde el principio, éramos conscientes de que este abandono podía suceder y no afectó al desarrollo del proyecto. 

**_/** Ya no forman parte del grupo_

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[García Pastrana, Carmen](https://github.com/cargarpas1) | HH | XX | YY | ZZ | II | Implementación HomePage
[Tinajero Herrera, Alba](https://github.com/albtinher) | HH | XX | YY | ZZ | II | Votación Binaria, votación Score y visualización del booth.
[Mayo Salvatierra, Inmaculada](https://github.com/mysInma) | HH | XX | YY | ZZ | II | Validación de lenguaje ofensivo, modo oscuro y claro en las votaciones y pie de página.
[Rivas Llamas, Manuel](https://github.com/mrivas10) | HH | XX | YY | ZZ | II | Bot de Telegram
[/Morales Borreguero, José Carlos/](https://github.com/JoseCarlosMorales) | HH | XX | YY | ZZ | II | Gráfica y descarga de datos de votación simple y binaria
[/Cuevas  Gallardo, José Antonio/](https://github.com/joscuegal1) | HH | XX | YY | ZZ | II | Gráfica y descarga de datos de votación múltiple y scoring



### Integración con otros equipos
La relación con el resto de los equipos (utrera) empezó siendo buena, hicimos alguna reunión para ver el seguimiento de cada proyecto, también nos preguntábamos dudas por el grupo de whatsapp que teníamos en común. Tras pasar varias semanas uno de los equipos dejó de interactuar con los demás produciendo las dudas de si iba a ser posible la integración. 

Al final de M3 el equipo que iba más avanzado decidió que no iba a integrar por cuestiones de tiempo. 

## Resumen ejecutivo


### Descripción del sistema
El proyecto decide-full-utrera-1 es una plataforma web de voto que permite hacer encuestas y votaciones a través de Internet. Dicha aplicación está basada en el framework de Django, además de usar tecnologías JavaScript como VueJS y ReactJS o frameworks CSS (Bootstrap). El proyecto está subdividido en distintos módulos independientes (ya que cada módulo puede trabajarse por separado sin necesidad de usar lenguajes diferentes) que están conectados entre sí mediante una API.

En el siguiente esquema se puede ver los módulos que componen Decide.

![](https://i.imgur.com/PIKHBHp.png)

A continuación, describimos la función que realiza cada uno de los módulos:
-	**Auth:** En una votación debemos autenticar a los votantes y asegurarnos de que no se vota más de una vez o de que el votante puede votar en esa votación.
-	**Censo:** Controla quién puede votar y quién ha votado, módulo que en principio no estaba relacionado pero que con la creación automática de censo hemos conseguido lo contrario.
-	**Votación:** Controla todo lo relacionado a las votaciones: las preguntas, las opciones que puede tener estas mismas, y su tipo de voto (si puede ser simple o binaria)
-	**Cabina:** Es donde el usuario navega para votar.
-	**Mixnet:** Subsistema que se encarga de la parte criptográfica de una votación. 
-	**PostProc:** Una vez realizado el recuento, tenemos una lista de números, este subsistema de encarga de traducir esa lista de números a un resultado coherente con el tipo de votación.
-	**Visualización:** Módulo encargado principalmente de mostrar los resultados finales de una votación, puede ser numérica o con gráficos.
-	**Store:** Se encarga del almacenamiento de los datos en la base de datos.



**¿Qué hacer después de instalar Ubuntu?**

1. `sudo apt update && sudo apt upgrade` para actualizar nuestro sistema.
2. Clonar nuestro repositorio.
3. Crear un entorno virtual para python, en donde instalaremos `wheel` y nuestras librerías de `requirements.txt`.
4. Crear nuestra base de datos y usuario en postgres.
5. Instalar nuestro editor de texto favorito.

