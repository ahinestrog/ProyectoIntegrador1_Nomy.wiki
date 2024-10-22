### 1. ¿Qué trabajo completaste en el sprint-03?

Durante este sprint se trabajó en los requisitos que en el backlog teníamos propuestos para esta entrega. Se desarrollaron varios requisitos, en cuanto al uso de la inteligencia artificial en el proyecto, utilizamos lo visto en clase y el uso de chatGPT a través de openai, con ello, se desarrolló el chatbot interface + IA al igual que las recomendaciones con inteligencia artificial con toda la lógica de la similitud del coseno y el uso de embeddings en la nueva vista de restaurants, vista creada de forma que fuera intuitiva la búsqueda de restaurantes.

Por el lado de la identidad de marca, en el home.html y en las demás vistas del proyecto implementamos el logo de la marca e incluimos nuestra paleta de colores de forma que resultara atractivo para el usuario y nos represente más como Ñomy.

En el sentido de la funcionalidad del apartado de cuentas de usuario, se implementó el que un usuario pueda darle una calificación (Estrellas) a un restaurante, al igual que un comentario general de como fue su experiencia en el restaurante, esto también se visualiza en la vista de los restaurantes. Además, en el mismo orden de ideas de búsquedas de restaurantes, en la vista de los restaurantes al final del todo, se le concedió la posibilidad de ver su historial de búsquedas de restaurantes.

### 2. ¿Te enfrentaste a algún problema en la realización o entrega del sprint-03?
Por el lado de cumplimiento de los requisitos sí, pues hubo un requisito que no pudimos completar que es el filtro de búsquedas de restaurantes de acuerdo a la distancia, precio y ratings, principalmente porque pese a que a cada restaurante le agregamos el tema de las direcciones con coordenadas geo esféricas por temas de tiempo no pudimos terminarlo.

Por el lado de la implementación nos enfrentamos a varios problemas con dos de los requisitos que desarrollamos, el historial de usuario, que a la hora de un usuario iniciar sesión y buscar restaurantes en la vista del restaurante no se evidencia nada, pero en esencia lo que se hace es que se hace una búsqueda entre la clave foránea entre la tabla de User (Default en Django) y la tabla de historial de búsqueda. Al igual que con los ratings y reviews que un usuario realiza a un restaurante, pues se hace una búsqueda entre la clave foránea entre restaurantes y usuarios pero esta calificación no se está guardando correctamente. 

### 3. ¿Qué has planeado para la próxima entrega (Sprint-04)?

Integrar más y mejor la identidad de marca en la página, planeamos cambiar las markers de cada uno de los restaurantes en el mapa interactivo a algo que haga mayor referencia a la comida disponible dentro de la página. Al igual que integrar la búsqueda de restaurantes directamente en el home y con el prompt dentro del mapa interactivo y no en la vista de restaurantes lo que creemos que le daría un plus en funcionalidad a la página. 

De esa misma forma, agendar una asesoría con el profe de forma que nos pueda ayudar y a orientar sobre como podríamos solucionar los errores que hemos venido presentando con la implementación de los requisitos de este sprint. 

Por último, se planea continuar con el desarrollo del proyecto empezando primero por los requisitos que quedaron faltando para esta entrega. Luego seguiremos con los de la próxima entrega teniendo en cuenta el nivel de dependencia puesto que hay unos requisitos que dependen de otros para poder funcionar correctamente.