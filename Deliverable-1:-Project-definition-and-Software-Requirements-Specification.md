# 1. Introduction
## 1.1 Purpose
Ñomy is a web application designed for travelers and food enthusiasts who want to discover local dining options, even without knowing the area. The application facilitates the search for restaurants and places to eat, highlighting local and lesser-known options, based on the user's cravings and preferences.

## 1.2 Scope
Ñomy focuses on providing personalized recommendations of nearby restaurants and dining venues. Through an AI-powered interactive character, the app not only suggests places to eat, but also presents menus, prices and customer reviews to help the user make informed decisions. Ñomy offers a more engaging and personalized experience than similar apps, such as Rappi or TripAdvisor, by emphasizing individual tastes and promoting local establishments.

## 1.3 Product Overview
### 1.3.1 Product Perspective
Ñomy is a web application that is expected to work autonomously. For the deployment of this, we will use different tools such as Django, which will serve as a tool for all the processing and connection to the database, and will also allow us to manage the HTML home of the program. For the management of system versions, two main tools will be used. Git Bash, which is the one that allows us to make the respective push and commit from the local repository to the remote repository, and on the other hand, GitHub, which will serve as a remote repository, file manager and as a means of communication between all members of the team. In addition, we will use Bootstrap for all the interface management and the visual and aesthetic part of the page. For the databases we will use mySQL, which will allow us to store valuable information such as user data, restaurant data and / or information that is considered relevant.
The most important connection is the one between Django and mySQL, in which Django is in charge of giving the orders of what to do and how to do it, and Bootstrap is in charge of showing it in a way that is friendly to the user's view and simultaneously extracts information from the database to the page and takes information from the page to the database. Database that is in constant modification and growth.

### 1.3.2 Product Functions
Ñomy's main features include:

Ñomy will allow users to register and authenticate, as well as create and customize their profiles to enhance their experience on the web. Users will be able to search for restaurants based on their specific cravings and preferences, receiving personalized recommendations powered by artificial intelligence. The search will be filtered by distance, price and rating, and will be displayed on an interactive map to make it easier to locate restaurants. In addition, the web will feature a ratings and reviews system, as well as a search and review history so users can review their past experiences. Ñomy will send notifications about news, promotions, and will allow integration with restaurant databases. Users will also be able to bookmark their favorite restaurants, make reservations and earn points and rewards for their interaction with the web page.

### 1.3.3 User Characteristics
Ñomy's target audience mainly comprises people between the ages of 15 and 65 who travel frequently and enjoy gastronomy, especially those interested in discovering new culinary experiences. These users, generally with basic knowledge of technology, can easily interact with web applications. The user interface is expected to be designed to be accessible and easy to use, ensuring a positive and satisfying experience for all. Users have the freedom to say in which area, type of food and in which restaurant they want to eat, however, they will also have the option to take the recommendations that the website itself will provide based on their preferences. 

### 1.3.4 Limitations
#### a) Regulatory policies:
Ñomy will comply with local and national laws in Colombia related to data protection (such as Law 1581 of 2012 on personal data protection) and food safety. Since it is an MVP (Minimum Viable Product), basic compliance with these regulations will be prioritized, with the possibility of adjustments and improvements in future versions.
#### b) Hardware limitations:
Ñomy is designed to run on modern desktop and mobile devices. However, due to the basic nature of the development, performance may not be optimal on older devices or devices with limited software resources, which could influence the way the user views and perceives the web page, either in speed or processing times.
#### c) Interfaces with other Applications:
Ñomy will integrate with APIs for user geolocation and AI-powered search engines to provide recommendations based on user request. Because it is an MVP(Minimum Viable Product), the integration will be done in a basic way, and changes or limitations in these APIs could affect the functionality of the web page.
#### d) Parallel Operation:
Although Ñomy must handle multiple users performing searches and reservations simultaneously, it is recognized that the ability to process operations in parallel may be limited. These limitations are due to server resources and database optimization in early stages of development.
#### e) Audit Functions:
Ñomy will include basic functions to track user activity history, such as searches and bookings. Data integrity and security will remain within the capabilities of what is expected of an MVP (Minimum Viable Product), with the possibility of enhancement in future versions.
#### f) Control Functions:
The system will have basic mechanisms to regulate access to the application, manage user permissions and validate entries. These functions will be implemented in a simple way to avoid errors and unauthorized access.
#### g) Signal Handshake Protocols:
The application will use standard protocols such as HTTPS to ensure secure data transmission between the client and the server, prioritizing basic security and data transmission settings.
#### h) Quality Requirements:
Although reliability is important, expectations are adjusted for Ñomy as an MVP(Minimum Viable Product). It is not expected to maintain a high availability of 99.5%, but a reasonable availability within the current technical constraints. Response times and error rates will be kept within what is acceptable for a product under development, without expecting high-end performance. However, there are two pillars that are considered extremely important, and those are: 1. Clarity and transparency in the data, 2. Clarity and transparency in our security protocols. Therefore, we expect a certain robustness in terms of data processing and security, intensifying efforts to improve our authorization and data processing systems.
#### i) Criticality of the Application:
Ñomy is not considered critical from a safety or health standpoint. The reliability of the recommendations and booking system will be basic, focused on meeting the essential needs of the user.
#### j) Safety and Security Considerations:
Although the protection of user data is a priority, security measures in Ñomy will be implemented in a simple manner since it is an MVP (Minimum Viable Product). Data encryption and basic authentication will be used, recognizing that vulnerability management may be improved in later versions.
#### k) Accessibility Considerations:
The Ñomy interface will be designed to be accessible and intuitive within the limitations of the MVP (Minimum Viable Product), considering users with different levels of technological experience. No major accessibility efforts are anticipated, but will be taken into account as much as possible, with potential improvements in future versions.

### 1.4 Definitions
### AI (Artificial Intelligence):
A branch of computer science that focuses on creating systems and programs capable of performing tasks that normally require human intelligence, such as speech recognition, decision making, problem solving and learning. Artificial intelligence uses algorithms and mathematical models to process data and improve its performance through experience.
### API (Application Programming Interface):
A set of functions and procedures that enable the creation of applications that access the features or data of an operating system, application or other service.
### HTML (Hypertext Markup Language):
A markup language used to create and structure content on the web. HTML defines the structure of a web page through the use of tags and attributes, which allow the organization of text, images, links and other multimedia elements.
### HTTPS (Hypertext Transfer Protocol Secure):
Internet communication protocol that protects the integrity and confidentiality of user data on computers and websites.
### MVP (Minimum Viable Product):
Basic version of a product that includes only the essential functionality needed to satisfy early users and gather valuable feedback for future development. The goal is to launch a product with as little effort and resources as possible to validate an idea in the market and make rapid iterations based on user feedback.

# 2. References
Función Pública. (2012, octubre 17). Ley 1581 de 2012: Protección de datos personales en Colombia. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981

Cloudflare. (s. f.). ¿Qué es HTTPS? https://www.cloudflare.com/es-es/learning/ssl/what-is-https/#:~:text=El%20protocolo%20de%20transferencia%20de,de%20las%20transferencias%20de%20datos.

Amazon Web Services. (s. f.). ¿Qué es una API? https://aws.amazon.com/es/what-is/api/

Wikipedia. (2024, agosto 10). Inteligencia artificial. https://es.wikipedia.org/wiki/Inteligencia_artificial

# 3. Specific Requirements
## 3.1 External Interfaces
Ñomy plans to integrate with several external interfaces to improve its functionality:

* Maps API : To provide an interactive map and make it easier to locate restaurants.
* IA’s API: To power the AI recommendation engine that provides personalized suggestions based on the user's cravings.

## 3.2 Functions
* FR-01: The system should be able to register a user and take that registration towards a database.
* FR-02: The system should be able to login a user taking the information from a database
* FR-03: The system could provide the user with the ability to personalize their profile, with data such as where they live, age or food preferences.
* FR-04: The system shall be able to give the user a text space where they are asked what they want to eat and recommend a place.
* FR-05: The system shall be able to give the user recommendations about what the user wants to eat.
* FR-06: The system shall be able to give the user an interactive map to navigate through the available restaurants.
* FR-07: The system should provide the user a filter to search by distance.
* FR-08: The system should provide the user a filter to search by price.
* FR-09: The system should provide the user a filter to search by rating.
* FR-10: The system could provide the user with the ability to comment reviews and give a restaurant a rating.
* FR-11: The system should provide the user with a search history about their recent searches.
* FR-12: The system should provide the user with a reviews history about their recent reviews.
* FR-13: The system should provide the user with a system of notifications.
* FR-14: The system shall be able to ask the user about their location and take that information towards the database as well the web.
* FR-15: The system shall be able to extract information about restaurants from the database to show it in the web page.
* FR-16: The system should be able to give the user the possibility of marking favorite restaurants.
* FR-17: The system should be able to offer the user the possibility of making a reservation at a specific time at an available restaurant.
* FR-18: The system should be able to offer the user the possibility of reporting a bug or a malfunction in the web.
* FR-19: The system could provide each available restaurant with a mini web page where they can contain the menu and possible promotions.
* FR-20: The system could provide a points and reward system for the most active users to gain some promotions.

## 3.3 Usability Requirements
* US-01: The web application must be consistent throughout its visual structure, using the same style and color palette.
* US-02: The web application should load quickly on any device connected to a stable Internet connection.
* US-03: The web application should provide clear feedback when actions such as adding or deleting a favorite restaurant are performed to confirm that the action was successful.
* US-04: The web application must control errors by displaying clear and useful messages.
* US-05: The web application must allow the creation of a habit (such as saving a restaurant as a favorite) within 2 seconds under normal loading conditions.

## 3.4 Performance Requirements
* PF-01: The home page should load within 5 seconds after logging in, showing favorite restaurants and their reservation status.
* PF-02: Changes in habits (such as marking a restaurant as a favorite) should be saved in the database in less than 4 seconds.
* PF-03: Database queries must return results in less than 1 second to maintain a smooth user experience.
* PF-04: The application must handle at least 10 restaurant creation, editing or deletion requests per second.
* PF-05: 80% of requests should have server response times of less than 2 seconds to ensure an acceptable user experience.

## 3.5 Logical Database Requirements
* DB-01: The User entity must be related to the Restaurant entity in a many-to-many relationship, allowing a user to have several favorite restaurants.
* DB-02: The relationship between users and meals should be one-to-many, allowing the user to search for a wide variety of meals and to find many restaurants selling the same meal.
* DB-03: The restaurant table must be able to handle a considerable volume of data, due to the frequency with which it will be consulted.
* DB-04: The user should have access to their searches and favorites at all times.
* DB-05: The first iteration of the database must allow for a large number of restaurants to ensure optimal performance.

## 3.6 Design Constraints
### **Compatibility with Existing Systems:** 
Ñomy will need to work well with some systems that restaurants already use, such as reservation systems or customer databases. This means that we may need to adapt the application so that it can integrate seamlessly with these older technologies.
### **Regulatory Compliance:** 
The application must comply with laws and regulations that protect personal data. This requires us to be very careful about how we collect, store and use user data, making sure it is always secure.
### **Online Data Storage:** 
All important information, such as users' personal data and app activities, should be stored online in a secure location. In addition, we must ensure that this data is always available and backed up to prevent loss.
### **Security Measures:** 
Ñomy must be a secure application. This means that data must be protected while it is being sent and when it is stored. In addition, we must use secure methods for users to identify themselves in the app and protect against possible cyber attacks.
### **Performance Requirements:** 
Ñomy must run fast and smoothly, even when many users are using it at the same time. This requires that we optimize the system well so that response times are short and the user experience is smooth.
### **Technical Limitations:** 
The design of Ñomy will have to adapt to what these tools allow us to do. This could limit some design options and will force us to choose components that are compatible with these technologies.
### **Accessibility for All:** 
The application must be easy to use for people with different abilities, including those with disabilities. This means that we will have to make sure that the design is accessible, for example, by using colors with good contrast and allowing navigation without the need for a mouse.
### **Project Constraints:** 
We have to take into account the deadlines available to develop Ñomy. This means that some functions could be simplified or postponed for later, concentrating first on what is most important for the website to work well from the beginning.

# 4. Video
Link YouTube: https://www.youtube.com/watch?v=g3CBX0OYAvQ 

# 5. Project Management
GitHub Repository: https://github.com/ahinestrog/ProyectoIntegrador1_Nomy 