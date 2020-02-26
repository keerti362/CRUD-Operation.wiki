Flow of Spring Boot Application is like
Main ->Entity->Repository->Service->Controller

* Entry point of Spring boot application is the class which contains @SpringBootApplication annotation and a static main method

*Entity class is to create the table with the specified fields

*Repository is extending the JpaRepository or CRUDRepository to automatically handle the inbuilt CRUD activities.
