### Integration
Below you can see how client connects with server on which REST resource.

* actuator.service.spec.ts ---> on ('/server/actuator/**') ---> Spring Acutator
* hall.service.ts ---> on ('/server/v1/api/halls/**') ---> HallResource.java
* movie.service.ts ---> on ('/server/v1/api/movies/**') ---> MovieResource.java
* movie-session.service.ts ---> on ('/server/v1/api/movie-sessions/**') ---> MovieSessionResource.java
* user.service.ts ---> on ('/server/v1/api/users/**') ---> UserResource.java
* auth.service.ts ---> on ('/server/v1/api/auth/**') ---> AuthenticationResource.java