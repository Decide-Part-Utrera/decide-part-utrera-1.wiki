# Apartados del documento 

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[García Pastrana, Carmen](https://github.com/cargarpas1) | HH | XX | YY | ZZ | II | Implementación HomePage
[Cuevas  Gallardo, José Antonio](https://github.com/joscuegal1) | HH | XX | YY | ZZ | II | Gráfica y descarga de datos de votación múltiple y scoring
[Tinajero Herrera, Alba](https://github.com/albtinher) | HH | XX | YY | ZZ | II | Votación Binaria y Votación Múltiple
[Rivas Llamas, Manuel](https://github.com/mrivas10) | HH | XX | YY | ZZ | II | Bot de Telegram
[Morales Borreguero, José Carlos](https://github.com/JoseCarlosMorales | HH | XX | YY | ZZ | II | Gráfica y descarga de datos de votación simple y binaria
[Mayo Salvatierra, Inmaculada](https://github.com/mysInma) | HH | XX | YY | ZZ | II | Votación Binaria y Votación Score 


### Integración con otros equipos

## Resumen ejecutivo


### Descripción del sistema
El proyecto decide-full-alcazaba es una plataforma web de voto que permite hacer encuestas y votaciones a través de Internet. Dicha aplicación está basada en el framework de Django, además de usar tecnologías JavaScript como VueJS y ReactJS o frameworks CSS (Bootstrap). El proyecto está subdividido en distintos módulos independientes (ya que cada módulo puede trabajarse por separado sin necesidad de usar lenguajes diferentes) que están conectados entre sí mediante una API.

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

Los cambios que hemos realizado son:

### Visión global del proceso de desarrollo
1. Creación de la issue

Entramos en el board de GitHub de nuestro equipo para crear una nueva issue. Esta nueva tarea debe de tener las etiquetas correspondientes para poder identificar sus características principales de un vistazo. Dicha issue será asignada a algún miembro o miembros elegidos por el coordinador. Tras esto la issue será trasladada a la columna de "In Progress".



2. Añadir nueva rama al repositorio

Todos los miembros de decide-full-alcazaba acordamos seguir el "golden-flow" por lo que se debe de crear una rama por cada issue y éstas deben ser creadas a partir de `develop`. Por lo que para comenzar a trabajar la tarea se debe crear una rama en GitHub con un nombre acordado. Este nombre sería el siguiente: `usuario-#numero-issue`.

Dentro de nuestra terminal ejecutamos el comando `git pull` para actualizar los cambios y tener la nueva rama en nuestro repositorio local.

3. Construcción del código fuente

Tras realizar las correcciones o modificaciones pertinentes, se comprueba que no existan errores mayores en el sistema y se procede a subir el código. Para ello, primero se usa `git add` y realizamos el commit con nuestra plantilla de equipo, para después pushear a la rama remota.

4. Unión con `develop`

Después de tener nuestra rama remota lista para unir con ´develop´, creamos una pull request que debe ser revisada por otra persona y luego mergeamos.

![](https://i.imgur.com/Wwszh41.png)

5. Cierre de la issue

### Entorno de desarrollo
Todos los miembros de decide-full-alcazaba-3 usan la misma configuración para el entorno de desarrollo. Se decidió plantearlo de dicha forma para evitar problemas posteriores o, en caso de surgir algún inconveniente, tener la misma configuración para evitar tener que lidiar con diferentes entornos para cada miembro.

Todos los integrantes disponen del Sistema Operativo "Ubuntu 20.04" (alguno de ellos dentro de WSL). Cada uno debe crearse su propio entorno virtual de Python, en donde instalaran las dependencias de dicho lenguaje.

Para el control de versiones se intentará utilizar en todo momento la terminal con Git, pero en caso de alguna complicación se ha decidido permitir el uso de herramientas como GitHub Desktop o GitKraken. Para la edición de código cada persona usará el editor que prefiera y cada uno se encarga de la configuración del mismo. Algunos ejemplos son:

| VSCode | Vim |
| ------ | ------ |
| ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/80px-Visual_Studio_Code_1.35_icon.svg.png) | ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9f/Vimlogo.svg/70px-Vimlogo.svg.png) |

A continuación se describe el procedimiento para instalar Ubuntu en un USB de forma correcta:

1. Disponer de una iso de [Ubuntu Desktop 20.04](https://ubuntu.com/download/desktop), un usb y VirtualBox instalado.
2. Crear nuestra máquina virtual para Ubuntu.
3. Dentro de VirtualBox debemos cambiar la configuración de nuestra máquina y señalar que se inicie en modo EFI.
4. Una vez se haya iniciado la máquina virtual, con el menú de VirtualBox, indicamos que se inserte el USB.
5. Iniciamos el launcher de Ubuntu que nos aparece en pantalla.
6. Seleccionamos idioma, teclado y tipo de instalación.
7. Muy importante, crear una partición EFI de unos 512 MBytes y despues nuestra particion ext4 montada en `/`. Además seleccionamos nuestro usb como motor de arranque.
8. Una vez terminado, reiniciamos el PC y seleccionamos iniciar con nuestro USB dentro de la BIOS.

**¿Qué hacer después de instalar Ubuntu?**

1. `sudo apt update && sudo apt upgrade` para actualizar nuestro sistema.
2. Clonar nuestro repositorio.
3. Crear un entorno virtual para python, en donde instalaremos `wheel` y nuestras librerías de `requirements.txt`.
4. Crear nuestra base de datos y usuario en postgres.
5. Instalar nuestro editor de texto favorito.

