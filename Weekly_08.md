## Alejandro Hinestroza Gómez: 
### 1. ¿Qué trabajo completaste la semana pasada?

Se construyó una nueva app dentro del proyecto referente a los restaurantes que en ñomy van a estar presentes. Se pobló la base de datos de restaurantes con ayuda del "Movies_initial" del taller #2 y con un poco de ayuda de chatGPT al que se le paso el archivo de "Movies_initial" y se le pidió que en el mismo formato creara uno con los restaurantes que ya teníamos marcados en el mapa con sus latitudes y longitudes. Para luego convertirlo a un archivo JSON y cargarlos a la base de datos.

En la semana se trabajó el taller #3 en clase, donde entre otras cosas aprendimos a manejar el api_keys y el cómo a través de ellas podemos acceder a herramientas como las de openai para la generación de imágenes y descripciones a través de un prompt. Con la ayuda de lo visto en el taller, en nuestro proyecto con el api_key y openai que se conectaba con chatGPT-3.5 pudimos generar las descripciones de cada de uno de los restaurantes de acuerdo con su nombre a través de un prompt. Ademas, con el api_key y dall-e pudimos generar las imágenes de cada restaurante de acuerdo con su nombre y un prompt pequeño. Imágenes que se guardaron en la carpeta "Media" del proyecto. 

### 2. ¿Te enfrentaste a algún problema?

Sí, a la hora de manejar el tema del api_key me surgieron muchos problemas de implementación, referentes a las versiones de openai que se estaban utilizando, pues la estructura de llamado del api_key al motor de búsqueda de openai no se estaba ejecutando de forma correcta, y era debido a que la versión local que tenía de openai no era la adecuada para la general el "response" de chatGPT o Dall-e, respectivamente. 

Además, presenté problemas con el path de las imágenes, pues cuando puse la imagen default para todos los restaurantes este no la acogió, y cuando se generaron cada una de las imágenes con Dall-e y se guardaron en la carpeta "media" este tampoco las reconoció y a la hora de correr el servidor, como es natural, no se muestran.

### 3. ¿Qué has planeado para esta semana?

Para la próxima semana, se tiene planeado contactar con el profesor y mirar el problema del path de las imágenes, y desde ya ver cómo podemos empezar a implementar el sistema de recomendaciones de acuerdo con las búsquedas de cada usuario y que este se integre con el mapa que ya se tiene.


## Samuel Gutiérrez Jaramillo:
### 1. ¿Qué trabajo completaste la semana pasada?
Durante la semana se estuvo realizando el taller 3 que trataba de la aplicación de API key de OpenAi, esto nos permitio aprender como, por medio de este taller pudimos implementar la generacion de imagenes y descripciones para cada pelicula en nuestra pagina web. Así mismo con la ayuda de esto, se implementó otra app dentro del proyecto.

### 2. ¿Te enfrentaste a algún problema?
Si, los problemas eran relacionados con la API key, problemas de versiones, etc. De lo cual no pude encontrar solucion y tuve que requerir la ayuda del docente para solucionar dicho error, luego de haber solucionado esto me dispuse a hacer el commit y el push al mi repositorio, allí presente otro problema relacionado con la API key pero se pudo solucionar también con la ayuda del profesor.

### 3. ¿Qué has planeado para esta semana?
Para esta semana tenemos pensado solicitar una asesoría con el profesor para solucionar unos errores en cuanto a las rutas de las imágenes ya que muchas de están no cargaban dentro de la pagina, adicional a esto, también se quiere empezar a tratar el tema de recomendaciones y búsquedas.


## María Clara Medina Gómez:
### 1. ¿Qué trabajo completaste la semana pasada?
Durante la semana pasada, trabajé en el diagrama _de High-Level Design _ y en sus correcciones además , en clase, realizamos el Taller 3, donde profundizamos en el uso de la API key de OpenAI con ChatGPT. Este ejercicio nos permitió facilitar la creación de imágenes y descripciones a través de prompts

### 2. ¿Te enfrentaste a algún problema?
Al realizar la segunda parte del taller, encontré algunos problemas debido a la confusión en ciertos aspectos.

### 3. ¿Qué has planeado para esta semana?
Tenemos planeado agendar una cita con el profesor para resolver algunas dudas y poder avanzar de manera optima  con el resto de requisitos que nos hacen falta 