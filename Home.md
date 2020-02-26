Flow of Spring Boot Application is like
Main ->Entity->Repository->Service->Controller

 Entry point of Spring boot application is the class which contains @SpringBootApplication annotation and a static main method

Entity class is to create the table with the specified fields

Repository is an interface which is annotated with the @Repository and is extending the JpaRepository or CRUDRepository to automatically handle the inbuilt CRUD activities.

service is an interface whcih is again annotated with @Service annotation and it has the method declarations of few crud operations like get,add,update and delete.

ServiceImpl is a class which is annotated with @Service annotation and is implementing a service interface and it gives the implementation to the methods which are return in the service interface.

In ServiceImpl class repository is autowired. Annotation @Autowired is used which means injecting a object dependency.


