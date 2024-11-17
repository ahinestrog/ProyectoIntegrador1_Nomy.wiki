### 1. ¿Qué trabajo completaste en el sprint-04?

Durante este sprint se trabajó en los requisitos propuestos en el backlog para esta entrega. Se desarrollaron varios requisitos, primero que todo logramos solucionar todos los errores referentes al historial de usuario y el sistema de calificaciones y ratings del sprint anterior y aunque ya se podía visualizar en la entrega anterior ya funciona y ambos sistemas los pusimos en una vista llamada "Cuenta" donde el usuario puede ver su historial de búsqueda y las reviews que ha hecho. Además, de la mano con [Twilio](https://www.twilio.com/en-us) desarrollamos 3 de los requisitos restantes que teníamos propuestos para este Sprint-04, que fueron el sistema de reportes, el sistema de notificaciones y el sistema de reservas. En los 3 requisitos lo que hacíamos es que dado un reporte o una reserva en cualquier restaurante, a través de las credenciales de Twilio que se conectaban por una apikey, al igual que la de openai para chatGPT, a nosotros nos llegaba, en el caso de un reporte nos llegaba un reporte, o en el caso de una reserva al usuario le llegaba una notificación al Whatsapp, que también siempre eramos nosotros. 

Además, para esta entrega implementamos ciertas mejorar en el UX de la página como con un Header más llamativo y botones que indicaran al usuario la sección de restaurantes, reservas y calificaciones. Asimismo, implementamos dos vistas más que son la de "Cuenta" donde como ya se mencionó el usuario puede sus reviews y su historial de búsqueda, y la de "Soporte" donde el usuario puede escribir directamente a nosotros reportando cualquier bug de la página, por ejemplo. 

### 2. ¿Te enfrentaste a algún problema en la realización o entrega del sprint-04?

No pues en cuanto a los errores que ya veníamos presentando ya teníamos identificado cual era el error y lo solucionamos de forma relativamente sencilla, y en cuanto a los requisitos nuevos desarrollados no fue para nada problemático la implementación, pues la documentación de [Twilio](https://www.twilio.com/en-us) era muy clara, aspecto que hizo que se agilizara el proceso. Aunque, hubo un requisito que no se pudo completar, que fue el del filtro de búsqueda de distancia, precio y ratings. [Backlog](https://github.com/users/ahinestrog/projects/4/views/1).

### 3. ¿Qué has planeado para trabajo futuro y mejoras futuras?

- Full Integration of Functionalities on the Home Page: Centralize all functionalities on the main page with the map, allowing users to view restaurants, perform specific searches, and complete actions directly from the map.

- Geolocated Search: Enable user location detection to automatically suggest nearby restaurants, prioritizing those that match the search term and are closest to the user’s current location.

- Advanced Interactivity on the Map: Allow users to access options like making a reservation, rating the restaurant, and writing a review when selecting a restaurant on the map, all without leaving the map view.

- Personalized User Profile: Create a personalized user area where each user can access their search history, rated restaurants, and reservations, providing a more customized experience and easy access to their past activities.

- Integration with Food Delivery Apps: Explore the possibility of linking Ñomy with food delivery apps so users can order from the available restaurants for delivery, expanding service options.